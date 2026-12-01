# Changelog

All notable changes to this project are documented here.

The format is loosely based on [Keep a Changelog](https://keepachangelog.com/).
Changes are recorded under `Unreleased` as they land on the development
branch, then moved under a version heading once `pyproject.toml`'s version is
bumped for a release.

## Unreleased

### Changed

- `DEFAULT_THERMS_PER_CCF` is now 1.038 (was 1.036): the average BTU factor on one account's 11 gas bills dated
  January through November 2026, replacing the EIA statewide estimate. Gas usage charges rise about 0.2%. Stored
  costs change only when they are recalculated.
- Documentation only: `docs/PRICING_API_PLAN.md` §6.1 records the `ha-dominion-sc` migration to the 0.4.0 pricing API.

## [0.4.0] - 2026-11-27

### Added

- **Pricing API** (docs/PRICING_API_PLAN.md, phases 1-5). Consumers can now price usage without reading a
  plan's charges:
  - `price_usage(plan, when, quantity, unit, *, cycle_usage_before=0, therms_per_ccf=...)` returns a `UsageCost`
    (amount, converted quantity, tariff period used, season, time-of-use period, tiers touched, unpriced
    charges). Tiered pricing splits an interval across any number of tier boundaries; the integration's copy
    assumed exactly two tiers.
  - `price_net_usage(plan, when, used, generated, unit, ...)` and `UsagePricer.price_net(...)` price an
    interval's usage and solar generation separately and net them, returning a `NetUsageCost` (`usage`,
    `generation`, net `amount` and `quantity`). Generation is credited at the same rate as usage at that
    moment, and the net always equals pricing the net quantity directly. `price_usage` also accepts a
    negative quantity and credits it the same way.
  - `rate_at(plan, when, cycle_usage=None)` returns a `RateQuote` for the price in force at a moment.
  - `UsagePricer` prices a chronological stream of reads, resetting cycle-to-date usage at billing-cycle
    boundaries (`observe()` counts usage without pricing it).
  - `BillingCycle`, `billing_cycle_length`, `estimate_billing_cycles` and `find_billing_cycle`, moved from
    ha-dominion-sc with the algorithm unchanged. `estimate_billing_cycles` accepts a `Forecast` as the anchor.
  - `resolve_plan_for(plan, when)` returns the tariff period in effect at a moment. Unlike the integration's
    version, it also honours `effective_to` for plans outside the catalog.
  - `UTILITY_TIMEZONE` and `utility_local_date(when)`. `dominionsc.time_of_use.LOCAL_TIMEZONE` stays as an
    alias, and `get_time_of_use_rate` now uses the shared conversion.
  - `MeterUnit` (`WATT_HOUR`, `CUBIC_FOOT`), `to_billing_units()` and `DEFAULT_THERMS_PER_CCF` (1.036
    therms per CCF, an estimate from the EIA's South Carolina average heat content over 24 months. Dominion's tariff
    converts with each billing cycle's average heat content, normally 0.95 to 1.40, so pass `therms_per_ccf` when you
    know it. The integration's `ft³ / 100` is a factor of 1, so gas costs priced through the library are about 3.6%
    higher than before.)
- `fixed_charges(plan, cycle)` prices a billing cycle's fixed charges: daily charges for each day of the cycle, using
  the tariff period in effect each day, and monthly charges (the $1.00 DER charge and the gas connection charge)
  once per cycle regardless of its length. Estimates only: a cycle is charged for the dates it is given;
  pro-rating and reconnection charges are out of scope, and the minimum-bill rule isn't modeled yet.
- `UsageRead.unit` and `RegisterReads.unit`: the reading unit from the feed's `espi:uom`. Unknown or
  conflicting codes give `None` and log one warning per feed. Both are new last fields with a default, so
  existing constructor calls are unaffected.
- `RatePlan.closed_to_new_customers` property.
- Documented that days with no data yet are absent from `async_get_register_reads` / `async_get_usage_reads`
  results rather than returned as zero-valued readings (checked against a live capture), so an all-zero day is
  real data and should not be filtered out. Covered by a new redacted fixture, `greenbutton_gas_recent.xml`.

## [0.3.0] - 2026-11-26

### Added

- `get_time_of_use_rate(plan, when)`, `TimeOfUseRate`, and `season_for(day)`: return the on-peak / off-peak /
  super-off-peak price in force at a given moment, including weekday and holiday rules. Seasons are chosen by
  calendar month, and a `TimeWindow` whose end is before its start crosses midnight.
- `Holiday` enum (New Year's Day, Memorial Day, Independence Day, Labor Day, Thanksgiving Day, Christmas Day) with
  `date_in(year)`, and `TimeOfUsePeriod.weekdays_only`, `TimeOfUsePeriod.excluded_holidays` and
  `TimeOfUsePeriod.applies_on(day)`, so a period's windows can be limited to weekdays excluding holidays.
- `time_of_use_charge()` options `on_peak_weekdays_only` and `winter_midday_super_off_peak`.

### Changed

- **Breaking:** Python 3.14 or newer is now required (was 3.11). Python 3.11-3.13 can no longer install or import
  the package.
- Ruff and mypy now target Python 3.14, and the CI test and publish jobs run on Python 3.14.
- The CI lint workflow now runs Ruff through `astral-sh/ruff-action` instead of installing the package with pip.
- Added PyPI classifiers, including `Programming Language :: Python :: 3.14` and `Typing :: Typed`.

### Fixed

- `typing.get_type_hints()` now works on every exported dataclass. `RatePlan`, `TimeOfUseRate`, `TimeWindow`,
  `TieredUsageCharge`, `TimeOfUseCharge` and `EligibilityRule` previously raised `NameError` because their field
  types were imported only for type checking.
- **Rate 5 and Rate 7 time-of-use windows before July 2026.** `RATE_5_2024`, `RATE_5_2025` and `RATE_7_2025` now
  limit on-peak to Monday-Friday excluding the six tariff holidays, and define super-off-peak as 1-5 AM only
  (no winter 12-3 PM window), as those tariffs state. The July 2026 plans (`RATE_5`, `RATE_7`) keep on-peak every
  day and the winter 12-3 PM super-off-peak window (PSC Order No. 2026-374).

## [0.2.0] - 2026-09-22

### Added

- `RatePlan.source_url`: link to the published tariff document a plan was transcribed from (empty string when
  not recorded).
- Superseded tariff periods, archived as `RatePlan` objects with `effective_to` set and their `source_url`:
  `RATE_1_2025`, `RATE_2_2025`, `RATE_6_2025`, `RATE_7_2025`, and `RATE_8_2025` (in effect 2025-07-23 to
  2026-06-30), plus `RATE_5_2024` (2024-09-01 to 2025-04-30), `RATE_5_2025` (2025-05-01 to 2026-06-30), and the gas
  plans `RATE_32V_2025` and `RATE_32S_2025` (both 2025-09-01 to 2026-06-30). Each is
  a complete plan: the Basic Facilities Charge, the DER charge, the usage / time-of-use / demand charges, and the
  adjustments. Rate 5's May 2025 tariff and July 23, 2025 revision publish the same prices, so they are a single
  period; the May tariff gives no calendar date ("first billing cycle of May 2025"), so its start is approximated
  as the first of the month; Rate 32V's September 2025 tariff ("1st billing cycle of September 2025") is treated
  the same way, as is Rate 32S's September 2025 tariff.
- `time_of_use_charge()` in `rate_plans/_common.py` builds the on-peak / off-peak / super-off-peak energy charge
  shared by Rates 5 and 7.
- `get_rate_plan_history(code)` returns every known period for a rate code,
  oldest first (the last entry is the current plan), and
  `get_rate_plan_for_date(code, on)` returns the plan in effect on a date, so
  callers can price historical usage. `RATE_PLAN_HISTORY` exposes the mapping.
  `get_rate_plan` and `get_available_rate_plans` still return current plans only.
- `py.typed` marker (PEP 561): the package now ships inline type information,
  so consumers get proper static type checking against `dominionsc` instead
  of falling back to `Any` everywhere. `RegisterReads` is now also
  re-exported from the top-level `dominionsc` package (previously only
  reachable via `dominionsc.models`), matching `Forecast` and `UsageRead`.
- `RATE_1` in `dominionsc.rates`: Rate 1 — Residential Service: Good Cents
  Rate. Closed to new customers since January 15, 1996; only dwellings
  already certified under the Good Cents Program may remain on it. Current
  pricing matches `RATE_6`'s seasonal tiered schedule.
- `pilot_id` constructor parameter on `DominionSC`: allows callers (e.g. the
  Home Assistant integration) to override the Bidgely multi-tenant pilot ID
  per-instance instead of relying solely on the hardcoded
  `const.BIDGELY_PILOT_ID`. Falls back to the library default when not given.

### Changed

- Each rate plan now sets its own `effective_from` (there is no longer a shared effective date), since
  tariffs can change independently.
- Rate plan definitions moved out of `rates.py` into one module per plan under
  `dominionsc/rate_plans/`, with shared values in `rate_plans/_common.py`. `dominionsc.rates` remains the
  public entry point that assembles the catalog, `RATE_PLAN_HISTORY`, and the lookup functions. No public API
  or values changed.

### Fixed

- **Gas consumption was inflated 1000x.** The Green Button parser ignored the
  `powerOfTenMultiplier` declared on each feed's `ReadingType`. Dominion's gas
  feed reports cubic feet (`uom=119`) with a multiplier of `-3`, so raw values
  (thousandths of a cubic foot) were returned as cubic feet (a 5 CCF bill showed
  as roughly 500,000 ft³). The multiplier is now applied to every reading in the
  feed. Electric feeds declare no multiplier and are unaffected.

## [0.1.0] - 2026-09-14

### Added

- **Declarative Residential Rate Catalog**: Added a complete, data-only residential tariff catalog in `dominionsc.rates` for Dominion Energy South Carolina (effective July 2026).
  - Includes electric rates: `RATE_2` (Low Use), `RATE_5` (Time of Use), `RATE_6` (Energy Saver), `RATE_7` (Time of Use Demand), and `RATE_8` (Standard).
  - Includes gas rates: `RATE_32S` (Standard) and `RATE_32V` (Value).
  - Added lookup functions `get_rate_plan(code)` and `get_available_rate_plans()`.
- **Rate Plan Data Models**: Added robust, immutable data models in `dominionsc.models.rate_plan` to represent tariff structures using a discriminated union for charges:
  - `DailyCharge`, `MonthlyCharge`, `FlatUsageCharge`, `TieredUsageCharge`, `TimeOfUseCharge`, and `DemandCharge`.
  - Supporting models: `Commodity`, `UsageUnit`, `Season`, `UsageTier`, `TimeOfUsePeriod`, `TimeWindow`, `EligibilityRule`, and `Adjustment`.
- Comprehensive unit tests for the rate catalog and models in `tests/test_rates.py` with 100% code coverage.
- `async_get_register_reads(account, start, end)` on `DominionSC`: returns
  `list[RegisterReads]`, keeping each physical meter register (ESPI
  UsagePoint) separate. Net-metered solar accounts now expose grid-delivery
  and solar-export as distinct registers rather than a single merged stream.
- `RegisterReads` model (`usage_point_id`, `flow_direction`, `reads`),
  exported from `dominionsc.models`.
- `parse_registers()` in the Green Button parser: groups interval readings by
  UsagePoint, accumulating all daily entries per register.
- CLI: a `register` column in CSV output, and register-aware console output,
  so grid and solar rows are distinguishable within a single service.

### Changed

- **Breaking (CLI output):** the CSV format gained a `register` column and is
  now `service,register,start_time,end_time,consumption` (five columns, was
  four). Anything parsing the previous 4-column output must be updated.
- The CLI now uses `async_get_register_reads()` internally instead of the flat
  `async_get_usage_reads()`.
- Reading signs are preserved as reported by the API. Solar-export registers
  carry negative values; the library does not normalize or relabel them.

### Fixed

- **Bidgely pilot ID** was hardcoded to the wrong value in two places, causing
  requests to be routed to the wrong pilot and return incorrect (estimated,
  hourly-quantized) data. The correct value is now centralized in
  `const.BIDGELY_PILOT_ID`.
- **Timezone handling** in usage-read requests: request-window dates were
  labeled UTC instead of the utility's local timezone, silently shifting the
  requested window. They are now interpreted in the configured timezone.
- Green Button parser handled a single `IntervalReading` element incorrectly
  (xmltodict returns a dict, not a list, for a single child); a feed with
  exactly one reading no longer errors.

### Internal

- Package refactored into focused modules: `config`, `transport`, `headers`,
  `urls`, `auth`, `client`, `parsers/`, and `models/`. The `dominionsc`
  module is now a backward-compatible re-export shim; the public API surface
  (`dominionsc.__all__`) is unchanged.
- Login flow builds an `AccountInfo` model internally instead of a positional
  `[[types], addr]` list, converting to the legacy shape only at the
  `async_get_accounts()` boundary for backward compatibility.
- Test coverage raised to 100% (182 tests), including fixture-based parser
  tests against redacted real-structure Green Button XML.

### Known follow-ups (not yet done)

- `async_get_accounts()` still returns the legacy positional
  `[measurement_types, service_address]` list. Migrating it to return
  `AccountInfo` directly is a breaking change deferred until the
  `ha-dominion-sc` consumer is updated in a coordinated version bump.
- Transport unification (F1) and the shared JSON-decode helper (F4) from the
  refactor plan remain intentionally deferred. See `docs/REFACTOR_PLAN.md`.
