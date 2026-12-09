0.11.1 (2026-12-08)
--------
- **(SECURITY)** Fix another panic if parsing truncated zone offsets, caused by an incomplete fix in v0.11.0

0.11.0 (2026-11-05)
--------
- Bump MSRV to 1.88 so we can get the `time` fixes
- **(SECURITY)** Fix a panic if parsing zone offsets containing multibyte characters; thanks Hsuan-Hao Hsu (許軒豪)

0.10.0 (2025-11-11)
-------------------
- Bump to Edition 2024 and MSRV 1.85
- Rename primary branch from `master` to `main`

0.9.1 (2025-11-11)
------------------
- Allow input timestamps to have 9 digits of fractional precision, even though RFC 5424 says 6 (@cbeck88, #26)
- Fix warning in `parse_param_value` on newer rustc versions
- Add dependabot

0.9.0 (2022-07-15)
------------------
- Allow inserting empty structured data through the `.entry()` method on StructuredData (@thijsc, #22)

0.8.0 (2022-01-28)
------------------
- Upgrade `time` dependency to 0.3 to resolve cargo audits
- Switch from Travis-CI to Github Actions for CI

0.7.0 (2020-09-24)
------------------
- Bump to Rust 2018 edition
- Bump MSRV to 1.34
- Add public `TryFrom` implementations for severity and facility (requested in #16)
- rustfmt/clippyize/etc

0.6.1 (2019-01-19)
------------------
- Fix sign error in numeric timezone offsets (thanks to @main-- for reporting this on GitHub)

0.6.0 (2018-07-14)
------------------
- Parse subsecond part of timestamps and include it as the `timestamp_nanos` field (thanks @bwtril-justin)

0.5.1 (2018-05-15)
------------------
- Allow terms (hostnames, appnames) to start with a hyphen

0.5.0 (2018-05-15)
------------------
- Remove `Severity::from_int`
- Rename `ProcIdType` to `ProcId`
- Remove rustc-serialize
- Implement `FromStr` for `SyslogMessage`, allowing more idiomatic parsing
- Implement Ord/PartialOrd/Eq/PartialEq in more places
- Make clippy and rustfmt happy

0.4.2 (2018-05-15)
------------------
- Make `docs.rs` build with all features

0.4.1 (2018-05-15)
------------------
- Fix bug parsing message with non-empty SD fields but empty message body

0.4.0 (2017-10-24)
----------
- Make `rustc-serialize` support optional behind the self-named feature flag
- Add optional `serde` support behind the `serde-serialize` feature flag

0.3.1 (2017-10-24)
-----------
- Use AsRef in the message parser instead of Into, since we do not *need* ownership
- Support sub-second timestamp resolution (Fixes #5 / #6)
- Add more tests
- Fix various clippy concerns

0.3.0 (2016-05-30)
------------------
- add Deref to StructuredMessage (#4, via @pzol)
- return more references instead of strings in the parser (#3)

0.2.0 (2016-02-22)
------------------
- add rustc_serialize integration
- store structured data in a map instead in nested structs
