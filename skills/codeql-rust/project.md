# codeql-rust — Project Skill

## Project Purpose

`dashpay/codeql-rust` is a CodeQL query pack (`dashpay/codeql-rust`) that enforces secret-material
handling rules on Rust workspaces. It was pulled out of `dashpay/base-sdk` (`maint/codeql/rust`) so
other Dash Rust repositories can use it. Its rules say a secret type must erase itself (zeroize on
drop), redact its contents in `Debug`/`Display`, compare in constant time, stay off growable buffers
(`Vec`, `String`, ...) and avoid `Copy`, and that secret values must not flow into leaking sinks.

Repository: `dashpay/codeql-rust`, default branch `develop`. Public. Maintainer: kwvg
(Kittywhiskers Van Gogh).

## Boundaries

- This repo is public. Do not expose private Dash/DCG context in GitHub review text.
- Review PRs only. Do not push code changes, branches, commits, or fix PRs unless explicitly requested.

## Tech Stack

- QL (CodeQL's query language), against `codeql/rust-all` (pinned exactly, `0.2.21` at onboarding) and
  `codeql/rust-queries`. The CodeQL CLI version is pinned in `.codeqlversion`.
- `just` recipes (`Justfile`, `contrib/*.just`) for init, format, compile, lint and SARIF output.
- Python helper `contrib/gen_srclines.py`: writes `sourceLineContent` model rows from Rust sources,
  a workaround for the Rust extractor not expanding `cfg_attr` token trees (github/codeql#20771).
- `third_party/codeql` submodule (github/codeql, shallow) supplies GitHub's QL query pack for linting
  the queries themselves.

## Repository Layout

The layout is in flux. At onboarding the pack lived in `maint/codeql/rust/`; open work moves the
library to `common/src/dashpay/rust/common/` and splits it into query packs:

- `secret.ql` — the query (`@kind problem`, `@id dashpay/codeql-rust`): growable secrets, unsound
  flat wipes, leaks and the other secret rules, built from the library modules.
- `lib/secret.qll` and `lib/secret/` — the rules (`SecretPolicySig`, `Secret<Policy>`), data flow
  (`SecretFlow`), `subtle` constant-time and `zeroize` erasure modelling.
- `lib/policy.qll`, `lib/types.qll`, `lib/traits.qll`, `lib/ast.qll`, `lib/paths.qll`,
  `lib/crates.qll`, `lib/filters.qll`, `lib/source_lines.qll` and friends — type classification,
  trait detection (extractor impls plus derive attributes read from source lines), item paths,
  workspace and crate filters.
- `defaults.model.yml` — the extensible predicates a consuming workspace fills in through a data
  extension: `secretTypes`, `secretVariables`, `allowCopyableTypes`, `allowEraseMethods`,
  `erasingTypes`, `storageTypes`, `ignoreLeak`, `ignoreSinks`, `ignoreTypes`.
- `template/qlpack.yml` — what a consumer copies to `.github/codeql/extensions/<name>` to supply its
  model rows.
- `contrib/ql-lint.qls` — GitHub's `ql-code-scanning` suite with a few exclusions.
- `.github/workflows/validate.yml` — fetch dependencies, `just fmt-check`, `just compile`, `just lint`
  (QL SAST, SARIF uploaded) on Linux arm64, plus a Windows smoke run.
- `.github/workflows/conventions.yml` — PR titles and commit subjects must use one of `build`,
  `docs`, `feat`, `fix`, `lint`, `refactor`, `test`, `misc`, `chore`, with no scope.

## Consumers

`dashpay/base-sdk` is the first consumer, through its own data extension. A change to an extensible
predicate's name, arity or meaning, or to the pack name, breaks every consumer's model rows silently:
the rows stop matching and the query loses coverage instead of failing.
