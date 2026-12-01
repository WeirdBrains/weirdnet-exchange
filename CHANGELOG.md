# Changelog

All notable changes to this crate are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the crate uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.0] - 2026-12-01

### Added

- `Granularity::FourHours`: 4-hour candles (`ms()` is 14,400,000, serde name `"four_hours"`),
  ordered between `OneHour` and `SixHours`. `Paper` builds and streams them like the other widths.

### Changed (breaking)

- `Granularity` is now `#[non_exhaustive]`. A `match` on it outside this crate needs a `_ =>`
  arm; later widths can then arrive in minor releases without breaking it.
- `Granularity::ALL` is now `&'static [Granularity]` (was `[Granularity; 6]`), so its type no
  longer changes when widths are added. Iterate with `for &g in Granularity::ALL` or
  `Granularity::ALL.iter().copied()`; `.len()` and indexing work as before.
- Migrating from 0.1: depend on `weirdnet-exchange = "0.2"`, add a `_ =>` arm to any exhaustive
  `match` on `Granularity`, and replace by-value iteration of `ALL` or uses of its array type.
  Serialized names of the existing widths are unchanged.
- Inserting `FourHours` shifts the implicit discriminants of `SixHours` (4 to 5) and `OneDay`
  (5 to 6), so `Granularity::SixHours as i64` style casts change. Comparisons between existing
  widths keep their order; serialized names are unchanged.

## [0.1.0] - 2026-11-25

### Added

- Exact decimal `Price` and `Qty` with increment rounding.
- Instruments: `Market`, `Product` with increments, limits, status and kind, and order checks.
- Orders: sides, types, time in force, client order ids, and an `Order` state machine.
- Accounts: fills, balances, fee tiers, positions with PnL, and margin summaries.
- Market data: trades, tickers, order book snapshots and deltas with gap checks, candles.
- `MarketData`, `Trading` and `Exchange` adapter traits with capabilities and paging.
- `CostModel` and `BookCostModel`; a shared token-bucket `RateLimiter`.
- Credentials typed by environment (`Credential<Live>`, `Credential<Test>`).
- `Paper`, an in-memory simulated exchange.
- `vault` feature: credentials from weirdnet-vault.
- `service` feature: market data as weirdnet-service hub topics.
