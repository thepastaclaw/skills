# rs-tenderdash-abci — Review Skill

## Review Posture

- Review base-to-head against the exact head SHA. This is a consensus-adjacent library: anything
  that hashes, signs, encodes or frames data must match Tenderdash exactly, and a mismatch shows up
  as a chain halt or a rejected block in `drive-abci`, not as a test failure here. For such changes,
  find the Tenderdash code it must match (the `dashpay/tenderdash` sister checkout, at the version
  `proto/build.rs` compiles) and compare, instead of judging the Rust in isolation.
- This is a public repo. GitHub comments are public; avoid private operational context.
- Respect the PR's stated scope and its "Breaking Changes" section. Put unrelated hardening in
  `out_of_scope_findings`. Prefer few, verified findings over style notes; rustfmt and clippy already
  run in CI.

## Correctness Focus

- Sign bytes and hashes (`signatures.rs`). Canonical vote and vote-extension encoding, the request-id
  prefixes (`dpbvote`, `dpevote`), chain id, quorum type and hash, height and round, field order and
  endianness must match Tenderdash's `types` package. A change to `calculate_sign_hash`, `Hashable`
  impls, or a header/state-id/block-id hash is consensus-critical: it needs a test vector taken from
  Tenderdash, not one produced by this code.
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
  `CHANGELOG.md` claim. A `DEFAULT_VERSION` bump should come with regenerated types and a changelog
  entry; breaking API or wire changes need `!` in the title and a "Breaking Changes" note.
- Generated code and codegen. Do not review generated protobuf output line by line; review
  `proto-compiler/` changes (archive download and extraction, the scratch `TENDERDASH_DIR`, attribute
  fix-ups in `constants.rs`) and whether the change regenerates what it should. Feature changes do not
  retrigger codegen (see `proto/Cargo.toml`), so look for stale-generated-code assumptions.
- Features and `no_std`. `tenderdash-proto` builds without `std`; code added to shared modules must
  not pull `std` in unconditionally. Default features include Docker-backed tests; a change that
  only compiles with default features is a finding.
- Downstream impact. Public API changes break `drive-abci` in `dashpay/platform` (sister checkout).
  Say what a consumer must change when the PR renames, removes or changes the meaning of a public
  item, and whether the PR marks it as breaking.

## Tests

New sign-hash, hash or Merkle behaviour should come with vectors from Tenderdash; server changes
with a socket test (`abci/tests/`). A missing test is a suggestion at most; if the PR's claimed
behaviour is actually wrong, report that defect itself.

## Things Not To Flag

- Formatting, import order and lints that `cargo fmt` and clippy enforce.
- Generated protobuf code style.
- Deprecated aliases kept on purpose (`sign_digest`, the `grpc` feature) unless the PR removes or
  changes them.
- Integration tests needing Docker; that is the repo's setup.
