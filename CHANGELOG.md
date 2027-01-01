# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0](https://github.com/joshka/tui-tracing/compare/v0.2.5...v0.3.0) - 2027-01-01

### Added

- [**breaking**] require Rust 1.95 and update parking_lot to 0.13 ([#77](https://github.com/joshka/tui-tracing/pull/77))
- [**breaking**] replace chrono with jiff ([#65](https://github.com/joshka/tui-tracing/pull/65))

### Other

- Lock file maintenance ([#86](https://github.com/joshka/tui-tracing/pull/86))
- Lock file maintenance ([#85](https://github.com/joshka/tui-tracing/pull/85))
- Run CI on ubuntu-26.04 ([#84](https://github.com/joshka/tui-tracing/pull/84))
- Update dtolnay/rust-toolchain digest to d915a31 ([#70](https://github.com/joshka/tui-tracing/pull/70))
- Update DavidAnson/markdownlint-cli2-action action to v25 ([#83](https://github.com/joshka/tui-tracing/pull/83))
- Update actions/create-github-app-token action to v3 ([#81](https://github.com/joshka/tui-tracing/pull/81))
- Update actions/checkout action to v7 ([#80](https://github.com/joshka/tui-tracing/pull/80))
- Update Rust crate tokio to v1.55.0 ([#79](https://github.com/joshka/tui-tracing/pull/79))
- Update Rust crate quanta to 0.13 ([#78](https://github.com/joshka/tui-tracing/pull/78))
- Update Rust crate itertools to 0.16 ([#75](https://github.com/joshka/tui-tracing/pull/75))
- Let Renovate merge every passing update ([#74](https://github.com/joshka/tui-tracing/pull/74))
- Update release-plz/action action to v0.5.149 ([#73](https://github.com/joshka/tui-tracing/pull/73))
- Update cargo non-major ([#72](https://github.com/joshka/tui-tracing/pull/72))
- replace Dependabot with Renovate ([#68](https://github.com/joshka/tui-tracing/pull/68))

## [0.2.5](https://github.com/joshka/tui-tracing/compare/v0.2.4...v0.2.5) - 2026-06-27

### Other

- harden maintenance automation ([#63](https://github.com/joshka/tui-tracing/pull/63))

## [0.2.4](https://github.com/joshka/tui-tracing/compare/v0.2.3...v0.2.4) - 2026-05-12

### Other

- Improve docs landing pages ([#62](https://github.com/joshka/tui-tracing/pull/62))
- Add README status badges ([#60](https://github.com/joshka/tui-tracing/pull/60))

## [0.2.3](https://github.com/joshka/tui-tracing/compare/v0.2.2...v0.2.3) - 2026-05-12

### Other

- Fix release-plz PR CI trigger ([#59](https://github.com/joshka/tui-tracing/pull/59))
- Use VHS-hosted README demo GIF ([#57](https://github.com/joshka/tui-tracing/pull/57))

## [0.2.2](https://github.com/joshka/tui-tracing/compare/v0.2.1...v0.2.2) - 2026-05-12

### Other

- Improve new-user onboarding docs ([#54](https://github.com/joshka/tui-tracing/pull/54))
- Decouple crossterm backend feature ([#55](https://github.com/joshka/tui-tracing/pull/55))
- Document library architecture ([#52](https://github.com/joshka/tui-tracing/pull/52))
- Add cargo-deny policy ([#51](https://github.com/joshka/tui-tracing/pull/51))
- Enable auto-merge gate ([#49](https://github.com/joshka/tui-tracing/pull/49))

## [0.2.1](https://github.com/joshka/tui-tracing/compare/v0.2.0...v0.2.1) - 2026-05-11

### Other

- Tune Dependabot updates ([#48](https://github.com/joshka/tui-tracing/pull/48))
- Improve demo affordances ([#47](https://github.com/joshka/tui-tracing/pull/47))
- Improve library documentation ([#45](https://github.com/joshka/tui-tracing/pull/45))

## [0.2.0](https://github.com/joshka/tui-tracing/compare/v0.1.0...v0.2.0) - 2026-05-11

### Other

- Fix detail style test lookup ([#44](https://github.com/joshka/tui-tracing/pull/44))
- Add release demo GIF to README
- Simplify README demo GIF flow ([#42](https://github.com/joshka/tui-tracing/pull/42))
- Refine detail view styles ([#41](https://github.com/joshka/tui-tracing/pull/41))
- Add source location controls ([#40](https://github.com/joshka/tui-tracing/pull/40))
- Add compact row overflow indicators
- Define formatting hierarchy ([#38](https://github.com/joshka/tui-tracing/pull/38))
- Add selected event detail rendering ([#35](https://github.com/joshka/tui-tracing/pull/35))
- Add viewer page movement controls ([#34](https://github.com/joshka/tui-tracing/pull/34))
- Add trace viewer selection state ([#33](https://github.com/joshka/tui-tracing/pull/33))
- Document contributor and VHS artifact rules
- Add VHS demo capture workflow ([#31](https://github.com/joshka/tui-tracing/pull/31))
- Expose structured viewer status ([#29](https://github.com/joshka/tui-tracing/pull/29))
- Expose retention status helpers ([#28](https://github.com/joshka/tui-tracing/pull/28))
- Track trace storage loss counts ([#27](https://github.com/joshka/tui-tracing/pull/27))
- release v0.1.0 ([#24](https://github.com/joshka/tui-tracing/pull/24))

## [0.1.0](https://github.com/joshka/tui-tracing/releases/tag/v0.1.0) - 2026-05-11

### Other

- Set up release publishing automation
- Shape production trace viewer API ([#23](https://github.com/joshka/tui-tracing/pull/23))
- Merge pull request #5 from joshka/dependabot/cargo/tracing-subscriber-0.3.20
- Merge pull request #3 from joshka/dependabot/cargo/bytes-1.11.1
- *(deps)* bump time from 0.3.36 to 0.3.47
- *(deps)* bump crossbeam-channel from 0.5.13 to 0.5.15
- add README
- initial implementation
