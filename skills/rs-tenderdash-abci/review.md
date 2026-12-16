# rs-tenderdash-abci — Review Skill

## Review Posture

- Review base-to-head against the exact head SHA. This is a consensus-adjacent library: anything
  that hashes, signs, encodes or frames data must match Tenderdash exactly, and a mismatch shows up
  as a chain halt or a rejected block in `drive-abci`, not as a test failure here. For such changes,
  find the Tenderdash code it must match in the `dashpay/tenderdash` sister checkout and compare,
  instead of judging the Rust in isolation. That checkout is Tenderdash's `dev` tip, which can be
  ahead of the release this library compiles (`DEFAULT_VERSION` in `proto/build.rs`); its release
  tags may be missing. Compare against the release itself, read with
  `gh api 'repos/dashpay/tenderdash/contents/<path>?ref=<DEFAULT_VERSION>' --jq .content | base64 -d`
  (or the PR's `TENDERDASH_COMMITISH`); a difference that only comes from an unreleased upstream
  change on `dev` is not a finding, at most a note.
- This is a public repo. GitHub comments are public; avoid private operational context.
- Respect the PR's stated scope and its "Breaking Changes" section. Put unrelated hardening in
  `out_of_scope_findings`. Prefer few, verified findings over style notes. CI enforces rustfmt on
  every PR; clippy runs only for `master` and does not fail the build. Do not raise pure lint or
  style findings either way.

## Correctness Focus

- Sign bytes and hashes (`signatures.rs`). Canonical vote and vote-extension encoding, the request-id
  prefixes (`dpbvote`, `dpevote`), chain id, quorum type and hash, height and round, field order and
  endianness must match Tenderdash's `types` package. A change to `calculate_sign_hash`, `Hashable`
  impls, or a header/state-id/block-id hash is consensus-critical: it should come with a test vector
  taken from Tenderdash, not one produced by this code (a missing vector is a suggestion; a wrong
  hash is the finding).
- Merkle (`merkle.rs`). Leaf and inner prefixes, the split point, an empty tree, single-leaf trees and
  index/total bounds must match Tenderdash's `crypto/merkle`. Proof verification must reject a path
  with the wrong length or an out-of-range index rather than return a root.
- Socket framing (`server/codec.rs`). Varint length prefixes, the `max_message_size` limit and its
  default, partial reads and buffer reservation: a peer-controlled length must never cause an
  unbounded allocation or a panic. Tenderdash is the trusted peer in practice, but a malformed or
  oversized frame must end the connection with an error, not crash the application.
- Server and dispatch (`server.rs`, `server/generic.rs`, `application.rs`). Request/response pairing
  and ordering per connection, cancellation and shutdown, and the mapping of every request type to
  its `Application` method. A new ABCI method needs the trait method, dispatch, `method_name` and
  logging covered together.
- Version handling. `check_version` and `ABCI_VERSION` decide whether an app accepts a Tenderdash
  node at the `info` handshake; check that a version bump keeps the compatibility the PR and
  `CHANGELOG.md` claim. A Tenderdash bump changes `DEFAULT_VERSION`, the workspace `version` and
  `CHANGELOG.md`; check what the new Tenderdash version changes in the protos and in `ABCISemVer`.
  Breaking API or wire changes need `!` in the title and a "Breaking Changes" note.
- Codegen. The protobuf types are generated at build time into `OUT_DIR` (or
  `TENDERDASH_PROTO_OUT_DIR`); nothing generated is committed, so a PR never "forgets to regenerate".
  Review `proto-compiler/` changes (archive download and extraction, the scratch `TENDERDASH_DIR`,
  attribute fix-ups in `constants.rs`) and hand-written code that depends on generated names. Feature
  changes do not retrigger codegen (see `proto/Cargo.toml`).
- Features and `no_std`. `tenderdash-proto` builds without `std` (`--no-default-features`); code
  added to shared modules must not pull `std` in unconditionally. CI builds and tests only with
  `--all-features`, so it does not catch a break in other feature sets. Confirm a suspected feature
  or `no_std` break with `cargo check` (for example `cargo check -p tenderdash-proto
  --no-default-features`) before reporting it.
- Downstream impact. Public API changes break `drive-abci` in `dashpay/platform` (sister checkout).
  Say what a consumer must change when the PR renames, removes or changes the meaning of a public
  item, and whether the PR marks it as breaking.

## Tests

New sign-hash, hash or Merkle behaviour should come with vectors from Tenderdash; server changes
with a socket test (`abci/tests/`). A missing test is a suggestion at most; if the PR's claimed
behaviour is actually wrong, report that defect itself.

## Things Not To Flag

- Formatting, import order and pure lint or style issues.
- Deprecated aliases kept on purpose (`sign_digest`, the `grpc` feature) unless the PR removes or
  changes them.
- Integration tests needing Docker; that is the repo's setup.
