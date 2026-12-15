# codeql-rust — Review Skill

## Review Posture

- Review base-to-head against the exact head SHA. These are security queries: the costly bugs are
  silent false negatives (a secret that leaks and is no longer reported), then false positives that
  push consumers into blanket `ignore*` rows. Prefer few, verified findings over style notes.
- This is a public repo. GitHub comments are public; avoid private operational context.
- Reason about QL semantics precisely: predicates are relations, not functions. Check for
  unintended cartesian products, missing `exists` bounds, negation over an unbounded set, and
  `bindingset` annotations that do not hold at every call site. A conjunct that can never be
  satisfied makes a rule vacuously silent; say which rule and why.
- Respect the PR's stated scope. kwvg splits work into small commits with exact subjects; put
  unrelated hardening in `out_of_scope_findings`.

## Validation Expectations

The CodeQL CLI and `just` may not be installed where the review runs. Reason from the source and the
PR's CI (`Validate CodeQL`, `Check conventions`); do not fail a review because you could not run them.
Where they are available, the repo gate is:

```bash
just init        # codeql pack install
just fmt-check   # codeql query format --check-only on every tracked .ql/.qll
just compile     # codeql query compile --check-only
just lint        # GitHub's QL queries over the pack, SARIF out (needs the third_party/codeql submodule)
```

Formatting is `codeql query format`'s output exactly; do not flag layout it produces. A PR that
adds an exclusion to `contrib/ql-lint.qls` or a suppression should say why.

## Correctness Focus

- Coverage. For a change to a rule, a type classification, trait detection or the data flow, ask
  what Rust code was reported before and is not now (and the reverse). Name a concrete Rust snippet
  that the change newly misses or newly flags.
- Item paths. Model rows address items as `crate::module::Type` (or function plus local variable).
  Check that path resolution handles re-exports, nested modules, generics and `impl` blocks the way
  the rows are written, and that a row whose parent resolves but whose item does not is reported, not
  silently dropped.
- Extensible predicates and the data model. A rename, arity change or new meaning of a predicate in
  `defaults.model.yml` breaks consumers' rows silently. It needs the template and default model
  updated together and should be called out for consumers (`dashpay/base-sdk`).
- Source-line scanning (`source_lines.qll`, `gen_srclines.py`). It compensates for the extractor not
  expanding `cfg_attr` token trees. Keyword lists, line ranges and path normalization (Windows
  separators too) must agree between the generator and the QL that reads its rows.
- Constant-time and erasure modelling (`subtle`, `zeroize`). Short-circuiting comparisons, early
  returns and branch-on-secret are the variable-time cases; `zeroize_flat_type` and similar are only
  sound in narrow cases the query spells out. Check that the modelled crate APIs match the versions
  consumers use.
- Query metadata. `@id`, `@kind`, `@precision`, `@problem.severity` and `@tags` drive code scanning;
  changing `@id` resets every consumer's alert history.
- Dependency pins. `codeql/rust-all` is pinned exactly because its API changes between releases; a
  bump needs the queries checked against the new library, not just a compile.

## Tests

The pack is gaining inline-expectation tests (Rust test cases annotated with expected results). A
rule change should come with a test case that would have failed before it, for both the reported
and the not-reported side. Missing tests are a suggestion, not a blocker, unless the PR claims a
behaviour it does not demonstrate.

## Things Not To Flag

- The stub README; documentation is in progress.
- `disallowScopes` / scopeless commit subjects; that is the repo's convention.
- The `ql/redundant-import` and `ql/missing-security-metadata` lint exclusions already in
  `contrib/ql-lint.qls`.
