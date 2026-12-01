# Developer Guide

This guide is written for developers of all experience levels who need to understand, maintain, or extend the `dominion-sc-power` library. It covers how the code is structured, how the individual modules relate to each other, and how to perform common maintenance tasks.

---

## Table of Contents

1. [What this library does](#what-this-library-does)
2. [Project layout](#project-layout)
3. [Setting up the development environment](#setting-up-the-development-environment)
4. [How the library works — end-to-end walkthrough](#how-the-library-works--end-to-end-walkthrough)
5. [Module reference](#module-reference)
6. [Testing](#testing)
7. [Common maintenance tasks](#common-maintenance-tasks)
8. [Important design decisions](#important-design-decisions)
9. [Known limitations and technical debt](#known-limitations-and-technical-debt)

---

## What this library does

Dominion Energy South Carolina customers can view their energy usage history and bill forecasts on the customer portal at `account.dominionenergysc.com`. This library automates that process programmatically by:

1. Logging in to the Dominion portal (including two-factor authentication).
2. Exchanging the Dominion session for a Bidgely access token (Bidgely is a third-party energy analytics platform Dominion uses to store metering data).
3. Downloading metering data as Green Button ESPI XML from Bidgely's API.
4. Parsing the XML into structured Python objects that callers can work with.
5. Pricing that usage in dollars under Dominion's residential tariffs (`pricing.py`, `billing.py`), so consumers
   don't have to know how a rate plan is structured.

The primary consumer of this library is the [ha-dominion-sc](https://github.com/sctigercat1/ha-dominion-sc) Home Assistant integration.

---

## Project layout

```
dominion-sc-power/
├── pyproject.toml          # Package metadata, dependencies, tool configuration
├── uv.lock                 # Locked dependency versions (commit this file)
├── README.md               # User-facing documentation
├── CONTRIBUTING.md         # Developer setup and workflow
│
├── src/dominionsc/         # Main package source code
│   ├── py.typed            # PEP 561 marker: the package ships inline type information
│   ├── __init__.py         # Public API surface — what callers import
│   ├── __main__.py         # `python -m dominionsc` entry point
│   ├── client.py           # DominionSC: the main class callers use
│   ├── auth.py             # Login flow and TFA handling
│   ├── transport.py        # HTTP transport layer (aiohttp wrapper)
│   ├── urls.py             # All URL builders in one place
│   ├── headers.py          # All HTTP header builders in one place
│   ├── config.py           # UtilityConfig dataclass
│   ├── const.py            # USER_AGENT and BIDGELY_PILOT_ID constants
│   ├── exceptions.py       # Exception hierarchy
│   ├── helpers.py          # create_cookie_jar() utility
│   ├── cli.py              # CLI argument parser and runner
│   ├── rates.py            # Public rate plan entry point: assembles the plans, mappings, history, and lookups
│   ├── rate_plans/         # One module per rate plan (RATE_*, archived periods, HISTORY) plus _common.py
│   ├── time_of_use.py      # get_time_of_use_rate(), TimeOfUseRate, season_for()
│   ├── local_time.py       # UTILITY_TIMEZONE, utility_local_date(): the utility's time zone
│   ├── units.py            # to_billing_units(), DEFAULT_THERMS_PER_CCF
│   ├── pricing.py          # price_usage(), rate_at(), price_net_usage() and their result types
│   ├── billing.py          # Billing cycles, fixed_charges(), UsagePricer
│   │
│   ├── models/             # Pure data classes (no network, no logic)
│   │   ├── account.py      # AccountInfo
│   │   ├── forecast.py     # Forecast
│   │   ├── usage_read.py   # UsageRead
│   │   ├── register_reads.py  # RegisterReads
│   │   ├── units.py        # MeterUnit (Wh, ft³)
│   │   └── rate_plan.py    # Full rate plan type system
│   │
│   └── parsers/            # Pure parsing functions (no network)
│       ├── forecast.py     # parse_forecast(): JSON dict → Forecast
│       └── greenbutton.py  # parse_registers(): ESPI XML → RegisterReads
│
├── tests/
│   ├── conftest.py
│   ├── fixtures/
│   │   ├── greenbutton_multi_register.xml
│   │   ├── greenbutton_gas_scaled.xml
│   │   └── greenbutton_gas_recent.xml
│   ├── legacy/             # Frozen copy of ha-dominion-sc's old pricing, for the equivalence test
│   ├── test_dominionsc.py
│   ├── test_parsers.py
│   ├── test_cli.py
│   ├── test_rates.py
│   ├── test_time_of_use.py
│   ├── test_local_time.py
│   ├── test_units.py
│   ├── test_pricing.py
│   ├── test_billing.py
│   ├── test_data_availability.py
│   ├── test_helpers.py
│   ├── test_headers.py
│   ├── test_urls.py
│   ├── test_config.py
│   ├── test_account.py
│   ├── test_transport.py
│   ├── test_exceptions_coverage.py
│   ├── test_main_coverage.py
│   └── test_public_api.py
│
├── docs/
│   ├── developer-guide.md  # This file
│   ├── api-reference.md    # Full public API reference
│   ├── ha-integration-contract.md  # What ha-dominion-sc can rely on
│   ├── troubleshooting.md  # Common errors and solutions
│   ├── CHANGELOG.md
│   ├── REFACTOR_PLAN.md    # Historical record of the modularization refactor
│   ├── PRICING_API_PLAN.md # Design, decisions and open questions for the pricing API
│   ├── reference/          # Copies of the Dominion tariff documents the billing rules cite
│   └── architecture/       # Mermaid architecture diagrams
│
├── .github/workflows/      # CI: lint.yml, test.yaml, python-publish.yaml
│
└── scripts/
    ├── setup.sh             # Creates .venv via uv sync
    ├── lint.sh              # Runs ruff format + check
    └── test.sh              # Runs pytest
```

### Backward-compatibility shims

Three files exist only to preserve old import paths for existing callers:

| File | Old import path | Now lives in |
|------|-----------------|--------------|
| `dominionsc.py` | `from dominionsc.dominionsc import DominionSC` | `client.py` |
| `forecast.py` | `from dominionsc.forecast import Forecast` | `models/forecast.py` |
| `usage_read.py` | `from dominionsc.usage_read import UsageRead` | `models/usage_read.py` |

Do not add new code to these shims. New code belongs in the appropriate module.

---

## Setting up the development environment

This project uses [uv](https://docs.astral.sh/uv/) for dependency management. Install Python 3.14+ and uv before starting.

```bash
# Clone the repository
git clone https://github.com/sctigercat1/dominion-sc-power.git
cd dominion-sc-power

# Create .venv and install all dependencies (including dev tools)
uv sync --extra dev

# Verify the setup — run the full test suite
uv run pytest
```

### Daily development commands

```bash
# Run tests
uv run pytest
uv run pytest tests/test_parsers.py -v           # one module
uv run pytest -k "test_login" -v                 # by name pattern

# Lint and format
uv run ruff format .                              # auto-format
uv run ruff check . --fix                         # lint + apply safe fixes
uv run ruff check .                               # lint only (no changes)

# Type checking (mypy is not a dev dependency; uv installs it on demand)
uv run --with mypy mypy src/dominionsc

# Build (creates dist/ — don't commit it)
uv build
```

The `./scripts/lint.sh` and `./scripts/test.sh` wrappers run the formatting, lint, and test commands above (not mypy).

---

## How the library works — end-to-end walkthrough

This section walks through exactly what happens when a caller runs:

```python
client = DominionSC(session, username, password)
await client.async_login()
registers = await client.async_get_register_reads("ELECTRIC", start, end)
```

### Step 1: Construction (`DominionSC.__init__`)

`DominionSC` stores credentials and creates a `UtilityConfig` object. The config is the single carrier of endpoint hostnames, the Bidgely pilot ID, the timezone, and the User-Agent string. Nothing else in the library holds these as local variables. The constructor accepts an optional `pilot_id: str | None = None` argument that overrides `UtilityConfig.pilot_id` (and thus `const.BIDGELY_PILOT_ID`) for that instance; when omitted, the library's default pilot ID is used.

### Step 2: Login (`async_login`)

`async_login` delegates to `LoginFlow.execute()` in `auth.py`. A complete login makes 8 HTTP requests. Request #3 is skipped when no TFA token is saved, and if there is no valid token the flow raises `MfaChallenge` at that point, before request #4:

| # | Method | Endpoint | Purpose |
|---|--------|----------|---------|
| 1 | GET | `/access/#login` | Fetch the login page; extract `__RequestVerificationToken` via regex |
| 2 | POST | `/fusionapi/LoginWebApi/Authenticate/` | Submit username + password |
| 3 | GET | `/fusionapi/LoginWebApi/Verify2FAToken/` | Verify a saved TFA token (skips interactive TFA if valid) |
| — | — | — | *If no valid token: raise `MfaChallenge` — caller handles TFA interactively* |
| 4 | GET | `/` (home page) | Get a fresh `__RequestVerificationToken` for authenticated calls |
| 5 | GET | `/fusionapi/AccountManagementWebApi/GetAccountListing/` | Confirm single-account constraint |
| 6 | GET | `/fusionapi/AccountSummaryWebApi/InitAccount/` | Retrieve service address |
| 7 | GET | `/fusionapi/BidgelyWebApi/GetBidgelySDKInit/` | Get encrypted Bidgely token |
| 8 | POST | `desc-prodapi.bidgely.com/v2.0/web/wc-session` | Exchange encrypted token for Bidgely Bearer token + user ID |

After login, `DominionSC` holds `access_token`, `user_id`, and `accounts` (the legacy `[[types], address]` list).

**The verification token** (`__RequestVerificationToken`) is a CSRF protection mechanism. It is embedded as a hidden input field in the HTML of both the login page and the authenticated home page. The library extracts it with a regex in `find_verification_token()` (`auth.py`) and sends it as an HTTP header on all AJAX calls.

**TFA flow:** After the username/password POST, the server always responds with `status: "twoFA"`. The library checks whether a saved `tfa_token` is available in `login_data`. If valid, it is verified with request #3 and login continues. If not valid or absent, `MfaChallenge` is raised carrying a `DominionSCTFAHandler` instance. The caller uses the handler to select a delivery option (SMS/email), deliver the code, and submit it. Successful submission returns a new `tfa_token` that can be saved to a JSON file for the next run.

### Step 3: Fetching register reads (`async_get_register_reads`)

1. Floor the requested date range to midnight in the utility's local timezone.
2. Convert to Unix timestamps (seconds since the UTC epoch).
3. Build the Bidgely `gb-download` URL in `urls.py` using the user ID, timestamps, and measurement type (`ELECTRIC` or `GAS`).
4. Add Bidgely headers (including the `Authorization: Bearer <access_token>`) from `headers.py`.
5. HTTP GET the URL. The response is a Green Button ESPI XML document.
6. Pass the XML to `parse_registers()` in `parsers/greenbutton.py`.
7. Return a `list[RegisterReads]`, one per distinct ESPI UsagePoint.

### Step 4: Parsing Green Button XML (`parse_registers`)

The Green Button ESPI XML has this general shape:

```xml
<feed>
  <entry>
    <title>Interval Consumption</title>
    <link href=".../UsagePoint/abc123/..."/>
    <content>
      <espi:IntervalBlock>
        <espi:IntervalReading>
          <espi:timePeriod>
            <espi:start>1748736000</espi:start>     <!-- local wall-clock time, encoded as epoch seconds -->
            <espi:duration>900</espi:duration>       <!-- 15 minutes = 900 seconds -->
          </espi:timePeriod>
          <espi:value>350</espi:value>               <!-- Wh -->
        </espi:IntervalReading>
        <!-- ... more readings ... -->
      </espi:IntervalBlock>
    </content>
  </entry>
  <!-- ... more entries, possibly for a second UsagePoint ... -->
</feed>
```

The parser:
1. Converts the XML to a dict using `xmltodict`.
2. Determines the unit for the whole feed from the `espi:uom` declared on the `ReadingType` entries: `72` is
   `MeterUnit.WATT_HOUR` and `119` is `MeterUnit.CUBIC_FOOT`. No `uom` gives `None` quietly; an unknown code, or
   more than one distinct code, gives `None` and logs one warning for the feed.
3. Determines the scale factor for the whole feed from the `powerOfTenMultiplier` declared on the `ReadingType` entries (`10 ** multiplier`; no multiplier means 1). Dominion's gas feed reports cubic feet with a multiplier of `-3`, so raw values are thousandths of a cubic foot and must be scaled. Electric feeds declare no multiplier. If a feed declares more than one distinct multiplier, no scaling is applied and a warning is logged.
4. Filters entries to those whose title starts with `"Interval Consumption"`.
5. Extracts the UsagePoint ID from the `<link href>` path using a regex.
6. Groups all entries by UsagePoint ID into `RegisterReads` objects, each carrying the feed's unit.
7. Decodes each `espi:start` as a UTC datetime and then attaches the utility's timezone without converting, because Bidgely encodes local wall-clock time in that field (a reading at 00:00 Eastern is sent as the epoch for 00:00 UTC). It then multiplies each raw value by the scale factor and sets the read's `unit`.

Days whose data isn't available yet are simply absent from the feed; the parser never sees zero-filled placeholder
days. A day of all-zero readings is real data (for example a gas account with no usage).

The `_ensure_list()` helper normalizes `xmltodict`'s behavior: it returns a `dict` when there is only one child element, but a `list` when there are multiple. Calling `_ensure_list()` makes callers work correctly in both cases.

---

## Module reference

### `client.py` — `DominionSC`

The class that library users instantiate. It holds all session state after login. It should not contain URL strings, header dicts, or pilot ID/timezone literals — those belong in `urls.py`, `headers.py`, and `config.py` respectively.

**Key methods:**

- `async_login()` — Run the full login sequence. Raises `MfaChallenge` if TFA is needed.
- `async_get_accounts()` — Returns the `[[types], address]` legacy list. Do not change the return type without coordinating with `ha-dominion-sc`.
- `async_get_forecast()` — Returns a `Forecast` for the current billing period.
- `async_get_register_reads(account, start_date, end_date)` — Returns `list[RegisterReads]` (preferred).
- `async_get_usage_reads(account, start_date, end_date)` — Flattened `list[UsageRead]` (backward compat).

### `auth.py` — `LoginFlow`, `DominionSCTFAHandler`

Contains the full multi-step login sequence in `LoginFlow.execute()` and the interactive TFA handler `DominionSCTFAHandler`. Extracted from the original `dominionsc.py` monolith so auth can be read and tested independently.

`find_verification_token(webpage, path, funct)` is a module-level function shared between `LoginFlow` and `DominionSC._find_verification_token()`.

### `transport.py` — `DominionSCURLHandler`

A thin `aiohttp` wrapper with a 30-second default timeout. `call_api(method, url, headers, json_data)` dispatches GET or POST, reads the response as UTF-8 text, and wraps `ClientError` into `CannotConnect`. All login and forecast flows use this; usage reads use `session.get` directly (a known inconsistency documented in the module).

`cache_buster()` returns a millisecond timestamp string used as the `_` query parameter on several endpoints that must not be cached.

### `urls.py` — URL builders

One function per endpoint. Each function takes a `UtilityConfig` and returns a complete URL string. This is the single greppable source of truth for "what endpoints does this library call." If an endpoint path changes, update only this file.

### `headers.py` — Header builders

Four functions that return fresh `dict[str, str]` instances. Never mutate the returned dict. The Bidgely pilot ID is added only here — never in any other module.

### `config.py` — `UtilityConfig`

A frozen dataclass that bundles endpoint hostnames, timezone, pilot ID, and User-Agent. A singleton `DEFAULT_CONFIG` is provided. `DominionSC` constructs one internally; you generally never need to create one yourself.

### `const.py` — Constants

Two values: `USER_AGENT` (Chrome browser string) and `BIDGELY_PILOT_ID`. See the comments in that file for the history of why the pilot ID matters.

### `exceptions.py` — Exception hierarchy

| Exception | When raised | Retryable? |
|-----------|-------------|------------|
| `CannotConnect` | Network failure, timeout, or connection error | Yes |
| `InvalidAuth` | Wrong credentials, expired session, multi-account | No |
| `MfaChallenge` | TFA is required and no valid saved token exists | — (caller must handle interactively) |
| `ApiException` | API response received but structure has changed | No |

`MfaChallenge.handler` carries a `DominionSCTFAHandler` instance. `CannotConnect` and `ApiException` carry `url`, `status`, and `response_text` for debugging.

### `parsers/greenbutton.py` — ESPI XML parser

Pure functions — no network, no aiohttp. Takes raw XML text, returns structured objects. The main entry point for register-aware parsing is `parse_registers(xml_text, timezone)`. The backward-compat flattening wrapper is `parse_usage_reads(xml_text, timezone)`.

### `parsers/forecast.py` — AMI JSON parser

Pure function `parse_forecast(payload, url)`. Takes the already-decoded JSON dict from `GetAccountAMIUsageAlerts`, returns a `Forecast`. Forecasted cost is computed as `currentCostPerDay * numberOfDaysInCurrentBill`.

### `models/` — Data classes

All pure data with no business logic.

**Usage and account models** (`models/usage_read.py`, `models/register_reads.py`, `models/forecast.py`, `models/account.py`):

| Model | Key fields |
|-------|-----------|
| `UsageRead` | `start_time`, `end_time`, `consumption` (Wh or ft³), `unit: MeterUnit \| None` |
| `RegisterReads` | `usage_point_id`, `flow_direction`, `reads: list[UsageRead]`, `unit: MeterUnit \| None` |
| `Forecast` | `start_date`, `end_date`, `cost_to_date`, `forecasted_cost`, `typical_cost: float \| None` |
| `AccountInfo` | `measurement_types`, `service_address_and_account_no`; `to_legacy_list()` |

**Rate plan models** (`models/rate_plan.py`) — see the `models/rate_plan.py` section below for the full type hierarchy:

| Model | Role |
|-------|------|
| `RatePlan` | Top-level tariff definition; `closed_to_new_customers` property |
| `DailyCharge` | Fixed $/day charge component |
| `MonthlyCharge` | Fixed $/billing-cycle charge component |
| `FlatUsageCharge` | Uniform $/unit charge component |
| `TieredUsageCharge` | Tiered blocks that can vary by `Season` |
| `UsageTier` | One cumulative tier within `TieredUsageCharge` |
| `TimeOfUseCharge` | Time-of-day pricing that can vary by `Season` |
| `TimeOfUsePeriod` | One named period (on-peak / off-peak / super-off-peak); can be limited to weekdays and exclude `Holiday`s via `applies_on(day)` |
| `TimeWindow` | A `[start, end)` clock-time range within a `TimeOfUsePeriod` |
| `DemandCharge` | Peak kW demand charge |
| `EligibilityRule` | Informational eligibility requirement |
| `Adjustment` | Informational billing adjustment |
| `Commodity` | `ELECTRICITY` / `GAS` enum |
| `UsageUnit` | `KWH` / `THERM` enum |
| `Season` | `SUMMER` / `WINTER` enum |
| `MeterUnit` (`models/units.py`) | `WATT_HOUR` / `CUBIC_FOOT` enum: the unit a reading is in |

### `rates.py` and `rate_plans/` — Rate plan catalog

Each plan is defined in its own module under `rate_plans/` (`rate_1.py`, `rate_2.py`, …, `rate_32v.py`). A module holds the plan's current `RATE_*` constant, any archived earlier periods, and a `HISTORY` tuple of every known period (oldest first, ending with the current plan). Each plan sets its own `effective_from`, since a plan's tariff can change independently of the others. Values shared by several plans (the adjustment lists, the DER fixed charge, and the `seasonal_tiers()` and `time_of_use_charge()` helpers) live in `rate_plans/_common.py`. `rates.py` is the public entry point: it imports the plans, builds the mappings and `RATE_PLAN_HISTORY`, and defines the lookup functions. Callers import from `dominionsc.rates` or `dominionsc`, never from `rate_plans`.

Declarative, hard-coded definitions of all current Dominion Energy SC residential tariffs (effective July 1, 2026), plus archived earlier periods for some plans. No network calls, no parsing — purely data. The plan constants (`RATE_1`, `RATE_2`, etc.) are assembled from types defined in `models/rate_plan.py` and stored in four read-only `MappingProxyType` mappings:

| Name | Contents |
|------|----------|
| `RESIDENTIAL_ELECTRIC_RATE_PLANS` | Rate 1, 2, 5, 6, 7, 8 — current plans, keyed by code string |
| `RESIDENTIAL_GAS_RATE_PLANS` | Rate 32S, 32V — current plans, keyed by code string |
| `RESIDENTIAL_RATE_PLANS` | All of the above merged |
| `RATE_PLAN_HISTORY` | Every known period per code as a tuple, oldest first; the last entry is the current plan |

**Lookup functions:** `get_rate_plan(code)` returns a `RatePlan | None`; `get_available_rate_plans()` returns a `tuple[RatePlan, ...]` of all current plans. Superseded periods live in `RATE_PLAN_HISTORY`; use `get_rate_plan_history(code)` or `get_rate_plan_for_date(code, on)` to price historical usage.

**Superseded periods:** `RATE_1_2025`, `RATE_2_2025`, `RATE_6_2025`, `RATE_7_2025`, and `RATE_8_2025` (effective 2025-07-23 to 2026-06-30, `effective_to` set) archive the prior tariffs, `RATE_32V_2025` does the same for gas (2025-09-01 to 2026-06-30), as does `RATE_32S_2025` for Rate 32S (2025-09-01 to 2026-06-30), and Rate 5 has `RATE_5_2024` (2024-09-01 to 2025-04-30) and `RATE_5_2025` (2025-05-01 to 2026-06-30). Each is a complete plan with its `source_url`, so historical usage can be priced with the same billing code. Rate 5's May 2025 tariff and July 23, 2025 revision publish the same prices, so they are one period; the May tariff only says "first billing cycle of May 2025", so its start is approximated as the first of the month. None of these are in the three `RESIDENTIAL_*` mappings.

**Rate plan breakdown:**

| Constant | Code | Commodity | Summary |
|----------|------|-----------|---------|
| `RATE_1` | `"rate_1"` | Electric | Good Cents — tiered rate; closed to new customers since January 15, 1996, only previously certified dwellings remain eligible |
| `RATE_2` | `"rate_2"` | Electric | Low Use — flat rate; requires ≤400 kWh each of the prior 12 billing periods |
| `RATE_5` | `"rate_5"` | Electric | Time of Use — three price tiers by time-of-day, varies summer/winter |
| `RATE_6` | `"rate_6"` | Electric | Energy Saver — tiered rate for energy-efficient homes meeting insulation/equipment requirements |
| `RATE_7` | `"rate_7"` | Electric | TOU Demand — time-of-use energy rate plus a kW demand charge |
| `RATE_8` | `"rate_8"` | Electric | Standard — tiered (two tiers per season); the default plan for most residential customers |
| `RATE_32S` | `"rate_32s"` | Gas | Standard Gas — monthly fixed + flat per-therm rate |
| `RATE_32V` | `"rate_32v"` | Gas | Value Gas — lower per-therm rate; requires ≥10 therm average in June/July/August |

### `models/rate_plan.py` — Rate plan type system

Defines all the dataclasses and enums that compose a `RatePlan`. All types are frozen (`frozen=True`) and slotted (`slots=True`). The `Charge` type alias is a discriminated union of the six concrete charge types, keyed on the `kind` literal field. Keep it a runtime union (`X | Y`), not a PEP 695 `type` alias, because `isinstance()` rejects `TypeAliasType`.

Keep the types used in dataclass field annotations as real imports, not under `if TYPE_CHECKING:`. Python 3.14 evaluates annotations lazily, so a type-only import still lets the module load but makes `typing.get_type_hints()` raise `NameError`. Ruff's `runtime-evaluated-decorators` setting in `pyproject.toml` stops it from moving these imports, and `tests/test_public_api.py` checks every exported dataclass.

```
RatePlan
├── charges: tuple[Charge, ...]
│   ├── DailyCharge          kind="daily"       — fixed $/day
│   ├── MonthlyCharge        kind="monthly"     — fixed $/cycle
│   ├── FlatUsageCharge      kind="flat_usage"  — uniform $/kWh or $/therm
│   ├── TieredUsageCharge    kind="tiered_usage"— tiered blocks, varies by Season
│   │   └── tiers_by_season: {Season → tuple[UsageTier, ...]}
│   ├── TimeOfUseCharge      kind="time_of_use" — rate by time-of-day, varies by Season
│   │   └── periods_by_season: {Season → tuple[TimeOfUsePeriod, ...]}
│   │       └── TimeOfUsePeriod
│   │           ├── windows: tuple[TimeWindow, ...]
│   │           └── weekdays_only, excluded_holidays: tuple[Holiday, ...]
│   └── DemandCharge         kind="demand"      — $/kW of peak demand
├── eligibility_rules: tuple[EligibilityRule, ...]  — informational
└── adjustments: tuple[Adjustment, ...]             — informational
```

**Enums:**
- `Commodity` — `ELECTRICITY` / `GAS` (StrEnum values: `"electricity"` / `"gas"`)
- `UsageUnit` — `KWH` / `THERM` (StrEnum values: `"kWh"` / `"therm"`)
- `Season` — `SUMMER` / `WINTER` (StrEnum values: `"summer"` / `"winter"`)
- `Holiday` — the six holidays named in time-of-use tariffs (New Year's Day, Memorial Day, Independence Day, Labor Day, Thanksgiving Day, Christmas Day)

### `cli.py` — Command-line interface

Separated from `__main__.py` so it can be imported and tested without running argparse or `asyncio.run()`. `build_parser()` returns an `argparse.ArgumentParser`. `run(args)` is the async main function. `main()` is the entry point called by `__main__.py`.

### `time_of_use.py` — Time-of-use rate lookup

`get_time_of_use_rate(plan, when)` prices one moment against a plan's `TimeOfUseCharge`. It converts `when` to `America/New_York` (naive values are taken as already local), checks the date is inside the plan's effective dates, picks the season with `season_for()` (calendar month), and returns the first period whose `applies_on(day)` is true and whose window contains the local clock time, falling back to the `fallback=True` period. Windows are half-open and may cross midnight. It does not look up the plan itself: callers pass the period in force, usually from `get_rate_plan_for_date()`. Most consumers should use `price_usage()` or `rate_at()` instead, which resolve the period themselves.

### `local_time.py` — Utility time zone

`UTILITY_TIMEZONE` is `America/New_York`. `to_utility_local(when)` and `utility_local_date(when)` are the only place a timestamp is converted to it; naive values are read as already local. Every date decision (tariff period, season, holiday, billing cycle) goes through them. `time_of_use.LOCAL_TIMEZONE` remains as an alias.

### `units.py` and `models/units.py` — Meter units

`MeterUnit` lives in `models/units.py` so `UsageRead` can use it without an import cycle; `units.py` re-exports it. `to_billing_units(quantity, unit, plan, *, therms_per_ccf)` converts Wh to kWh or ft³ to therms and raises `ValueError` when the unit doesn't measure the plan's commodity. Floats go through `str` on the way to `Decimal`. `DEFAULT_THERMS_PER_CCF` is 1.038: Dominion converts by each billing cycle's average heat content (Gas General Terms and Conditions III.B, in `docs/reference/`), which isn't in the feed, so the default is the average BTU factor on one account's gas bills dated January through November 2026.

### `pricing.py` — Pricing usage

`price_usage()`, `rate_at()` and `price_net_usage()` all start with `resolve_plan_for(plan, when)` (in `rates.py`), so callers pass the current plan and get the period that applied. Each plan must have exactly one usage charge (two raise `ValueError`); a plan with none prices at zero. Tiered amounts are the difference in cumulative cost before and after the interval (`_tier_split`), which handles any number of tiers, intervals crossing several boundaries, and negative quantities (solar export) symmetrically. Time-of-use pricing delegates to `get_time_of_use_rate()`. `DemandCharge` names are reported in `unpriced_charges` and never priced. `None` means no period is in effect or the plan's data can't price that moment. Amounts are unrounded `Decimal`s.

### `billing.py` — Billing cycles, `UsagePricer` and fixed charges

`estimate_billing_cycles()` is the integration's algorithm, moved unchanged: it walks back and forward from the forecast's current cycle using `billing_cycle_length()`'s observed month table. Cycles can be off by a day or two. `UsagePricer` prices reads in time order and resets cycle-to-date usage when a read falls in a different cycle; a read counts as out of order only when it is earlier both as an instant and on the local wall clock, so both labellings of the hours around a DST change are accepted (Green Button feeds include nonexistent spring-forward times such as 02:45). `fixed_charges(plan, cycle)` charges daily charges per day at that day's tariff period and monthly charges once per cycle, from the period on the cycle's last day.

### `helpers.py`

Single function: `create_cookie_jar()`. Always pass the result to `aiohttp.ClientSession`. See the function docstring for why `quote_cookie=False` is required.

---

## Testing

The test suite is in `tests/` and uses `pytest` with `pytest-asyncio` (in `auto` mode).

```bash
# Run all tests with coverage
uv run pytest

# Run a specific file
uv run pytest tests/test_parsers.py -v

# Run tests matching a name pattern
uv run pytest -k "login" -v

# Show coverage report in terminal
uv run pytest --cov=dominionsc --cov-report=term-missing
```

### Test categories

| File | What it tests | How |
|------|---------------|-----|
| `test_dominionsc.py` | `DominionSC`, `DominionSCURLHandler`, `DominionSCTFAHandler` | Mocks HTTP via `AsyncMock`/`patch` |
| `test_parsers.py` | `parse_registers()`, `parse_usage_reads()`, `parse_forecast()` | Pure/fixture-based |
| `test_cli.py` | `build_parser()`, `run()`, `_handle_mfa()` | Mocked async |
| `test_rates.py` | Rate plan catalog, superseded periods, and history lookups | Pure assertions |
| `test_time_of_use.py` | `get_time_of_use_rate()`, `season_for()`: periods, holidays, windows, time zones, errors | Pure assertions |
| `test_helpers.py` | `create_cookie_jar()` | Pure assertions |
| `test_headers.py` | All header builder functions | Pure assertions |
| `test_urls.py` | All URL builder functions | Pure assertions with mocked `cache_buster` |
| `test_config.py` | `UtilityConfig`, `DEFAULT_CONFIG` | Pure assertions |
| `test_account.py` | `AccountInfo`, `to_legacy_list()` | Pure assertions |
| `test_transport.py` | `cache_buster()` | Pure assertions |
| `test_exceptions_coverage.py` | Exception `__str__` formatting | Pure assertions |
| `test_main_coverage.py` | `python -m dominionsc` entry point | Mock |
| `test_public_api.py` | `typing.get_type_hints()` resolves on every exported dataclass; `isinstance()` works with the `Charge` union; every pricing name is exported | Runtime introspection |
| `test_local_time.py` | `utility_local_date()`, `resolve_plan_for()`, `closed_to_new_customers` | Pure assertions |
| `test_units.py` | `espi:uom` parsing, `to_billing_units()` | Pure/fixture-based |
| `test_pricing.py` | `price_usage()`, `rate_at()`, `price_net_usage()`: tiers, seasons, time of use, flat, gas, solar netting, edge cases | Pure assertions, values ported from `ha-dominion-sc` |
| `test_billing.py` | Billing-cycle estimation, `UsagePricer`, `fixed_charges()`, and the equivalence test against `tests/legacy/` | Pure assertions; the equivalence test is marked `slow` |
| `test_data_availability.py` | Days with no data yet are absent; all-zero days are kept | Fixture-based |

### Test fixtures

`tests/fixtures/greenbutton_multi_register.xml` is a redacted real-structure Green Button XML with two UsagePoints (grid delivery and solar export). Use it to test multi-register parsing. `tests/fixtures/greenbutton_gas_scaled.xml` is a gas feed whose `ReadingType` declares `powerOfTenMultiplier=-3`; it covers the consumption scaling described above. `tests/fixtures/greenbutton_gas_recent.xml` is a real gas capture trimmed to two days, requested through the day it was captured; it shows that days with no data yet are absent. If you add new parsing behavior, add a corresponding fixture or extend the XML.

Fixtures made from real captures must be redacted: replace customer, UsagePoint, MeterReading, IntervalBlock, ReadingType and LocalTimeParameters ids and every `urn:uuid` with `REDACTED_*` placeholders, and keep timestamps and values.

### The legacy equivalence test

`tests/legacy/ha_pricing.py` is a frozen copy of `ha-dominion-sc`'s 0.3.0-era pricing (`cost.py`, `billing.py` and the cycle-tracking loop of `aggregation.py`, with Home Assistant parts removed). `test_usage_pricer_matches_legacy` prices 16 months of synthetic reads for every catalog plan through both and requires per-read and total agreement within 1e-9 USD. Its gas cases pin `therms_per_ccf=1`, the factor the old code hard-codes. Skip it for a quick run with `uv run pytest -m "not slow"`, and delete the package once the integration has migrated to the library's pricing.

### Mocking HTTP

Tests mock HTTP at the `DominionSCURLHandler.call_api` level for the login/forecast flows, and at `session.get` for the usage reads flow. See the existing tests in `test_dominionsc.py` for examples of the required `AsyncMock` setup.

---

## Common maintenance tasks

### Update the User-Agent string

If the Dominion portal starts rejecting requests, update `USER_AGENT` in `src/dominionsc/const.py`. Copy the value from your browser's DevTools (Network tab → any Dominion request → Request Headers → `User-Agent`).

### Add a new endpoint

1. Add the URL builder function in `src/dominionsc/urls.py`. Follow the existing function signature: `def my_endpoint_url(config: UtilityConfig) -> str:`.
2. Add the corresponding header dict function in `src/dominionsc/headers.py` if the endpoint needs different headers from existing builders.
3. Call the new URL and header functions from `auth.py` or `client.py` as appropriate.
4. Add a test in `tests/test_dominionsc.py` that mocks the new HTTP call.

### Add a new model field

1. Add the field to the dataclass in `src/dominionsc/models/`.
2. Update the parser that populates the model (`parsers/forecast.py` or `parsers/greenbutton.py`).
3. Update any tests that assert on the model's fields.
4. Add the new field to the public documentation in `docs/api-reference.md`.

### Update rate plans

Rate plans are defined one per module in `src/dominionsc/rate_plans/` using types from `src/dominionsc/models/rate_plan.py`; `src/dominionsc/rates.py` assembles them into the public catalog. Dominion Energy SC typically publishes updated tariffs on July 1 each year.

**When rates change (price adjustments only):**

1. Archive the outgoing values first so historical usage can still be priced. In each affected plan module (for example `rate_plans/rate_8.py`), copy the current plan to a new constant (for example `RATE_8_2026`) with the old `effective_from` and an `effective_to` set to the day before the new effective date, and insert it in that module's `HISTORY` ahead of the current plan (oldest first). Import it in `rates.py` and add it to `rates.py`'s `__all__` and to `dominionsc/__init__.py` and its `__all__`. Each archived period defines its own dates in its plan module, as `RATE_6_2025` and `RATE_8_2025` do. Record the fixed charges and `source_url` too, so the archived period is a complete plan.
2. Update `effective_from` on the current `RATE_*` constant in each affected `rate_plans/rate_*.py` module (plans whose tariff did not change keep their existing date).
3. Update the `Decimal` amounts in the same constants (e.g., `DailyCharge(amount=Decimal("0.36164"))`) and set `source_url` to the link for the new tariff document.
4. Update `tests/test_rates.py` — find the assertions for the changed plan and update the expected values, and add tests for the archived period. Add a pricing test in `tests/test_pricing.py` for a date on each side of the change, so `price_usage()` is shown to switch periods.
5. Update the effective dates and any changed plan details in `docs/api-reference.md` and `docs/ha-integration-contract.md`, and add a `docs/CHANGELOG.md` entry.

**When a new charge type or structure is added:**

1. If the new structure doesn't map to any existing `Charge` subclass, add a new frozen dataclass in `models/rate_plan.py` following the existing pattern (add a `kind: Literal["..."]` discriminant field).
2. Add the new type to the `Charge` type alias in `models/rate_plan.py`.
3. Export the new type from `src/dominionsc/__init__.py` and add it to `__all__`.
4. Use the new type in the relevant `RATE_*` constant in its `rate_plans/rate_*.py` module.
5. Add tests in `test_rates.py`.
6. Document the new type in `docs/api-reference.md` under the Charge union table.
7. Decide how pricing handles it. A new usage-based charge needs a branch in `pricing.py` (`_usage_charge()`, `rate_at()` and `_price_billing_units()`); a new fixed charge needs handling in `billing.fixed_charges()`; a charge that can't be priced per interval should be listed in `unpriced_charges` like `DemandCharge`. Add tests in `test_pricing.py` or `test_billing.py`.

**When a new plan is added:**

1. Create `rate_plans/rate_xx.py` defining `RATE_XX = RatePlan(...)` and `HISTORY = (RATE_XX,)`, following an existing plan module.
2. In `rates.py`, import the constant and its module, add it to the appropriate mapping (`RESIDENTIAL_ELECTRIC_RATE_PLANS` or `RESIDENTIAL_GAS_RATE_PLANS`), add `rate_xx.HISTORY` to the tuple that builds `RATE_PLAN_HISTORY`, and add the constant to `__all__`.
3. Export the new constant from `dominionsc/__init__.py` and its `__all__`.
4. Add tests in `test_rates.py`.
5. Document it in `docs/api-reference.md` under the rate plan catalog table, and in `docs/ha-integration-contract.md`.

**When a plan is removed or superseded:**

1. Set `effective_to` on the constant rather than deleting it or its module — this preserves the historical record.
2. Remove it from the relevant `RESIDENTIAL_*` mapping in `rates.py` so it no longer appears as a current plan.
3. Leave its `HISTORY` in the tuple that builds `RATE_PLAN_HISTORY`, so the code still resolves through `get_rate_plan_history()` and `get_rate_plan_for_date()`. Note that the last history entry of a discontinued plan then has `effective_to` set instead of being current.
4. Keep the exports in `dominionsc/__init__.py` and `__all__` while callers may still price historical usage with the constant.
5. Update `tests/test_rates.py` and `docs/api-reference.md`.

Rate plans are purely declarative data — changing them does not affect the API communication logic.

### Update the gas therm factor

`DEFAULT_THERMS_PER_CCF` in `src/dominionsc/units.py` is an estimate. If better evidence turns up (for example a gas bill showing CCF and therms for a cycle), update the constant and its docstring, the expected values in `tests/test_units.py` and `test_gas_default_therm_factor` in `tests/test_pricing.py`, the plan's Q1 in `docs/PRICING_API_PLAN.md`, and the CHANGELOG. Tests that compare against the integration's old output keep `therms_per_ccf=1`.

### Add a reference document

Keep copies of Dominion documents the billing rules rely on in `docs/reference/`, and list each in `docs/reference/README.md` with its source URL, the date it was copied, its effective date and what it's used for. When Dominion revises one, add the new copy alongside the old one (put the effective date in the file name) and update the citations.

### Add TFA support for a new delivery method

The `DominionSCTFAHandler.async_get_tfa_options()` method currently maps phone numbers and email addresses from the API response to a `dict[str, str]`. If Dominion adds new TFA delivery methods (e.g., authenticator apps), update that method in `src/dominionsc/auth.py` to include the new option.

### Debug a login failure

1. Run the CLI with `-vv` for debug-level logging: `python -m dominionsc -vv`
2. Check the exception type and the `url`/`response_text` fields:
   - `CannotConnect` → network issue (DNS, timeout, TLS)
   - `InvalidAuth` → wrong credentials or multi-account setup
   - `ApiException` → the API response structure has changed; compare `response_text` to the parser code
   - `MfaChallenge` → expected; the caller must handle TFA interactively

---

## Important design decisions

### Why two APIs?

Dominion Energy SC uses Bidgely as a third-party energy analytics platform. The customer portal handles authentication, account management, and bill forecasts. Actual metering data (15-minute interval reads) is stored and served by Bidgely. The login sequence must bridge both systems: Dominion issues an encrypted token that Bidgely accepts to issue a Bearer token.

### Why `quote_cookie=False`?

`aiohttp`'s default `CookieJar` percent-encodes characters in cookie values. Dominion's session cookies contain raw `=` characters that must not be encoded. Using `quote_cookie=False` preserves the exact cookie value that the server sends. Always use `create_cookie_jar()` when constructing the `aiohttp.ClientSession`.

### Why keep the `[[types], address]` return format?

`async_get_accounts()` returns a heterogeneous list (`[list[str], str]`) rather than the `AccountInfo` dataclass that the login flow now uses internally. This is intentional backward compatibility for `ha-dominion-sc`, which destructures the return as `accounts, service_addr = await api.async_get_accounts()`. Changing this return type is a breaking change and requires a coordinated update to the consumer.

### Why separate `parse_registers` from `parse_usage_reads`?

Solar/net-metered accounts have two physical registers in the same API response: one for grid delivery (positive values) and one for solar export (negative values). Merging them with `parse_usage_reads` produces overlapping timestamps and mixed signs with no way to distinguish the registers. `parse_registers` keeps them separate so consumers can handle each register independently.

### Why does pricing live in the library?

The integration used to carry its own copy of the tariff logic, and a library fix to the Rate 5/7 weekday and holiday rules didn't reach it, so it overpriced weekend and holiday peak hours. With pricing in the library, a tariff fix reaches every consumer by upgrading. The design and every decision are recorded in `docs/PRICING_API_PLAN.md`.

### How exact is pricing?

As close as the evidence allows, never exact. Dominion doesn't publish its billing calculations, so the library follows the tariffs and observed data and documents each approximation: estimated billing-cycle boundaries, the gas therm factor, and a cycle that spans a tariff change being charged day by day. Pro-rating on first or last bills and reconnection charges are deliberately out of scope: the library prices the data and billing dates it is given.

### Why is `flow_direction` in `RegisterReads` but unreliable?

The ESPI specification includes a `flowDirection` field to indicate whether a register measures delivered or generated energy. Dominion Energy SC reports `flowDirection=1` for both the grid-delivery and solar-export registers, making it useless for distinguishing them. The field is preserved in case other utilities' data populates it correctly, but Dominion Energy SC consumers must not rely on it.

---

## Known limitations and technical debt

| Issue | Location | Notes |
|-------|----------|-------|
| Usage reads use `session.get` directly rather than `DominionSCURLHandler` | `client.py:_async_get_request` | Pre-existing inconsistency; changing it requires updating test mocks |
| `async_get_accounts()` returns a legacy list format | `client.py` | Needs coordinated breaking-change update with `ha-dominion-sc` |
| Single-account constraint is hard-coded | `auth.py` | Multi-account support unknown; report if you encounter it |
| TFA is always expected | `auth.py` | Accounts without TFA raise `InvalidAuth`; report if you encounter it |
| Bidgely pilot ID default is hard-coded | `const.py` | Ideally discovered per account; callers can override it per instance with the `pilot_id` constructor argument. See the note in `const.py` |
| Data is delayed 24–48 hours | External | Bidgely's metering pipeline delay; nothing the library can change. Days not yet available are absent from the feed |
| Billing cycles before the current one are estimated | `billing.py` | Only the forecast's current cycle is known; earlier and later cycles may be a day or two off |
| Gas therm factor is an estimate | `units.py` | Dominion's per-cycle heat content isn't published; 1.038 is the 2026 average from one account's bills |
| A tariff change inside a billing cycle is applied day by day | `rates.py`, `billing.py` | Unverified; the tariffs say "first billing cycle of", which may mean the whole cycle switches (plan Q2) |
| Minimum-bill floor for net-metered credits isn't modeled | `pricing.py`, `billing.py` | Deferred |
