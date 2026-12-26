# Changelog

## Unreleased

* `plan --check-psql` parses SQL with [bytebase/omni](https://github.com/bytebase/omni) instead of libpg_query. It accepts PostgreSQL 18 syntax, and the error message now has the form `ERROR: ... (SQLSTATE 42601)`. psql meta-commands (e.g. `\getenv`) are no longer reported.

* Build without cgo. The Linux binaries are statically linked.

## [0.7.2] - 2026-11-04

* Build with Go 1.27.3, which rejects certificate chains through the compromised eMudhra intermediate CAs (CVE-2026-111943). The fix is compiled into the binary, so upgrade from earlier releases.

## [0.7.1] - 2026-10-15

* Fail on a malformed `--exclude` pattern. [pull#141](https://github.com/winebarrel/qrev/pull/141)

* The Homebrew cask writes the `postflight_steps` stanza instead of `postflight`, which Homebrew 7 deprecates.

## [0.7.0] - 2026-08-31

* Add `--exclusive` / `--exclusive-wait` to `apply`, to make apply runs on one database mutually exclusive.

## [0.6.0] - 2026-06-25

* Show execution time. [pull#86](https://github.com/winebarrel/qrev/pull/86)
