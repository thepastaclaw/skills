# rs-tenderdash-abci — Project Skill

## Project Purpose

`dashpay/rs-tenderdash-abci` is the Rust library an application uses to run on Tenderdash, Dash's
fork of Tendermint/CometBFT: the ABCI++ data types, a socket/TCP server, a gRPC client/server, and the
sign-bytes, hashing and Merkle code that must match Tenderdash bit for bit. Dash Platform's
`drive-abci` (in `dashpay/platform`) is its main consumer. It began as a partial fork of
tendermint-rs.

Repository: `dashpay/rs-tenderdash-abci`, default branch `develop`. Public. Maintainers include
lklimek and QuantumExplorer; some PRs are opened by Claudius (an AI agent) on lklimek's behalf.

## Boundaries

- This repo is public. Do not expose private Dash/DCG context in GitHub review text.
- Review PRs only. Do not push code changes, branches, commits, or fix PRs unless explicitly requested.
- `AGENTS.md` is the repo's own contributor guide; follow it.

## Crates

- `abci/` (`tenderdash-abci`): the `Application` trait (one method per ABCI++ request: `info`,
  `init_chain`, `check_tx`, `prepare_proposal`, `process_proposal`, `extend_vote`,
  `verify_vote_extension`, `finalize_block`, snapshots, ...), the request dispatcher and
  `check_version`, the server (`server.rs`, `server/generic.rs`, `server/codec.rs`: length-delimited
  protobuf over Unix sockets or TCP), `signatures.rs` (`Signable`/`Hashable`: sign hashes for votes,
  vote extensions and commits, block/header/state-id hashes), `merkle.rs` (Tenderdash's RFC 6962
  tree: root, Merkle paths, root from a path) and `tracing_span.rs`.
- `proto/` (`tenderdash-proto`): types generated at build time from Tenderdash's protobuf files,
  plus hand-written serializers (`serializers/`), time handling and errors. Builds `no_std` when
  neither the `client` nor the `server` feature is on (`GenerationMode::NoStd`, module
  `tenderdash_nostd`), and has tonic gRPC client/server modes. Nothing generated is committed.
- `proto-compiler/` (`tenderdash-proto-compiler`): downloads the Tenderdash source archive for a
  commit-ish, extracts the protos, and runs prost/tonic codegen with the attribute fix-ups in
  `constants.rs`.

## Versions

- `MAJOR.MINOR` follows the Tenderdash release line (2.0.x targets Tenderdash 2.0.x); `PATCH` is the
  library's own.
- `proto/build.rs` `DEFAULT_VERSION` is the Tenderdash version compiled by default;
  `TENDERDASH_COMMITISH` overrides it. `scripts/release.sh -t <tenderdash> -a <library>` bumps both.
- `ABCI_VERSION` is generated from Tenderdash's `ABCISemVer`; `check_version` accepts a Tenderdash
  whose ABCI version matches `^MAJOR.MINOR` (or `^MAJOR.MINOR.0-<pre>` for a prerelease) of it.
- `CHANGELOG.md` uses Keep a Changelog; release PRs update it.

## Build, Test and CI

From `AGENTS.md` and `.github/workflows/`:

```bash
cargo fmt --all -- --check
cargo clippy --all-features -- -D warnings      # AGENTS.md; CI runs clippy only for master
cargo test --workspace --all-features            # some abci tests start a Tenderdash Docker container
cargo test -p tenderdash-abci --no-default-features --features server,tcp,unix   # without Docker
cargo doc --no-deps --all-features
```

`protoc` from the upstream protobuf releases must be on `PATH` (distribution packages are not
supported). Rust edition 2024, MSRV in the workspace `rust-version`. CI also runs cargo audit,
Docker image builds and docs publishing. Dependabot opens dependency and action bumps.
