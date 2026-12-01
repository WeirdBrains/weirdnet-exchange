# Handoff

Running notes for [weirdnet-exchange](https://github.com/WeirdBrains/weirdnet-exchange), newest first.

## 2026-12-01: released v0.2.0

- What changed: [0.2.0 on crates.io](https://crates.io/crates/weirdnet-exchange/0.2.0)
  ([docs.rs](https://docs.rs/weirdnet-exchange/0.2.0)) with the 4-hour candles and breaking
  `Granularity` changes from the entry below. Tagged
  [v0.2.0](https://github.com/WeirdBrains/weirdnet-exchange/releases/tag/v0.2.0). The
  [site page](https://net.weirdbrains.com/crates/exchange) shows 0.2.0.
- Commits: `1a005f1` (code, tests, docs), `085bbdc` (test counts in this file), `aa8d780`
  (`release: v0.2.0`, made by `scripts/weirdnet_release.py cut --minor`) and this entry.
- Checks: CI passed on `085bbdc` (Linux checks, macOS and Windows tests with all features);
  the release script's checks (fmt, clippy, tests and docs with all features) passed before
  tagging; `cargo publish` verified the package; crates.io lists 0.2.0 and docs.rs built it.
- Not tested: as in the entry below. `Cargo.lock` pins `sha2` 0.11.2, which is now yanked on
  crates.io (pulled in through the optional `vault` feature's dependencies; applications
  resolve their own lock).
- Left: nothing for 0.2.0.
- Next: venue adapters map their native 4-hour interval to `Granularity::FourHours`.

## 2026-12-01: 4-hour candles and a non-exhaustive `Granularity`, for 0.2.0

- What changed: `Granularity::FourHours` (4-hour candles, `ms()` 14,400,000, serde
  `"four_hours"`, between `OneHour` and `SixHours`), asked for by the Morph team. `Paper` builds
  and streams 4-hour candles through `Granularity::ALL`. Breaking, so the next release is 0.2.0:
  `Granularity` is `#[non_exhaustive]` (outside matches need `_ =>`), `Granularity::ALL` is
  `&'static [Granularity]` instead of `[Granularity; 6]`, and the implicit discriminants of
  `SixHours` and `OneDay` move up by one. README has an "Upgrading from 0.1" section and the
  [changelog](CHANGELOG.md) lists the migration.
- Commits: this commit (code, tests, README, changelog and this entry).
- Checks: `cargo fmt --check`; `cargo clippy --all-targets --all-features -D warnings`;
  `cargo test --all-features` (13 unit tests, 7 paper-exchange tests, a vault test, a hub test
  and 2 doc tests); `cargo doc --no-deps --all-features` with `-D warnings`;
  `cargo package --locked`; `cargo semver-checks` against
  [0.1.0](https://crates.io/crates/weirdnet-exchange/0.1.0) with the version at 0.2.0 passes
  (as a 0.1.x release it fails on `enum_marked_non_exhaustive` and
  `enum_no_repr_variant_discriminant_changed`, as expected).
- Not tested: any real venue's 4-hour candles (there are no adapters); `MarketHubs` with
  4-hour candles beyond the existing hub test.
- Left: release 0.2.0 and update the [site](https://net.weirdbrains.com/crates/exchange) (done, above).
- Next: venue adapters map their native 4-hour interval to `Granularity::FourHours`.

## 2026-11-25: released v0.1.0

- What changed: the first release, [0.1.0 on crates.io](https://crates.io/crates/weirdnet-exchange/0.1.0),
  with the API described in the entry below. Tagged
  [v0.1.0](https://github.com/WeirdBrains/weirdnet-exchange/releases/tag/v0.1.0).
- Commits: `1b8908f` (`release: v0.1.0`, made by `scripts/weirdnet_release.py`) and this entry.
- Checks: CI passed on `1869681` (Linux checks, macOS and Windows tests with all features);
  the release script's checks (fmt, clippy with all features, tests with all features, docs)
  passed before tagging; `cargo publish` verified the package; crates.io lists 0.1.0.
- Not tested: as in the entry below. docs.rs builds the documentation from the upload.
- Left: nothing for 0.1.0.
- Next: venue adapters in their own crates, built on these traits.

## 2026-11-25: initial crate, unreleased

- What changed: the first implementation. Exact decimal `Price` and `Qty`; `Market`,
  `Product` and `InstrumentKind` (spot, dated future, perpetual) with order checks; orders
  (`Side`, `OrderType`, `TimeInForce`, `OrderSize`, `ClientOrderId`, `OrderRequest`) and the
  strict `Order` state machine; `Fill`, `Balance`, `FeeTier`, `Position`, `PositionBook`,
  `MarginSummary`; `Trade`, `Ticker`, `OrderBook` with snapshot, delta and gap checks,
  `Candle` and `CandleBuilder`; the `MarketData`, `Trading` and `Exchange` traits with
  `Capabilities` and paging; `ExchangeError` and `RejectReason`; `BookCostModel`;
  `RateLimiter`; `Credential<Live>` and `Credential<Test>`; the in-memory `Paper` exchange; the
  `vault` feature (`VaultSecret`, [weirdnet-vault](https://crates.io/crates/weirdnet-vault)
  0.1) and the `service` feature (`MarketHubs`,
  [weirdnet-service](https://crates.io/crates/weirdnet-service) 0.1). No exchange adapters and
  no network calls. Version 0.0.0 until the first cut (0.1.0).
- Commits: `df02393` (crate), `13f9410` (docs), `48e4159` (CI and release config), and this
  entry.
- Checks: `cargo fmt --check`; `cargo clippy --all-targets -D warnings` with default,
  no-default, `vault`, `service` and all features; `cargo test` with default, no-default and
  all features (11 unit tests, 6 paper-exchange tests, a vault test, a hub test and 2 doc
  tests); `cargo doc --no-deps --all-features` with `-D warnings`; `cargo package --locked`;
  `weirdnet_release.py validate`.
- Not tested: any real venue (there are no adapters); the paper exchange under concurrent load;
  vault-backed credentials with a file-backed vault or the OS keychain (tests use an in-memory
  vault); hubs served over weirdnet-net to remote subscribers; Windows and macOS until the first
  CI run.
- Left: CI on GitHub; the 0.1.0 release (both done, see above).
- Next: venue adapters in their own crates, built on these traits.

---

A [Weird Brains](https://weirdbrains.com) project.
