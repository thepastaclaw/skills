# codeql-rust — Review Skill

## Review Posture

- Review base-to-head against the exact head SHA. These are security queries: the costly bugs are
  silent false negatives (secret handling that was reported and no longer is), then false positives
  that would push a consumer into blanket `ignore*` rows. Prefer few, verified findings over style
  notes.
- This is a public repo. GitHub comments are public; avoid private operational context.
- Reason about QL semantics precisely: predicates are relations, not functions. Look for unintended
  cartesian products, missing `exists` bounds, negation over an unbounded set and `bindingset`
  annotations that do not hold at every call site. A conjunct that can never be satisfied makes a
  rule silently report nothing; say which rule and show why.
- Respect the PR's stated scope. kwvg splits work into small commits with exact subjects. Put
  unrelated hardening, and requests to model more APIs than the PR touches, in
  `out_of_scope_findings`.

## Validation Expectations

The CodeQL CLI and `just` may not be installed where the review runs. Reason from the source and the
PR's CI (`Validate CodeQL`, `Check conventions`); do not fail a review because you could not run them.
Where they are available, the repo gate is:

```bash
just init        # codeql pack install
just fmt-check   # codeql query format --check-only on every tracked .ql/.qll
just compile     # codeql query compile --check-only
just test        # inline-expectation tests (once the PR's base has them)
just lint        # GitHub's QL queries over the pack, SARIF out (needs the third_party/codeql submodule)
```

Formatting is exactly `codeql query format`'s output; do not flag layout it produces. A new exclusion
in `contrib/ql-lint.qls` or a new suppression should say why.

## Correctness Focus

- Coverage. For a change to a rule, type classification, trait detection or the data flow, ask what
  Rust code was reported before and is not now, and the reverse. Name a concrete Rust snippet the
  change newly misses or newly flags.
- Item paths (`paths.qll`). Model rows name items as `crate::module::Item`; `secretVariables` rows
  are bare variable names, and `ignoreSinks` rows are a function path plus a local variable. Crate
  re-exports are deliberately not resolved as a second spelling: each item has one path. A row
  whose crate is in the workspace and whose parent module resolves, but whose item does not, must be
  reported (the unresolved-model-row rule). Rows whose parent module is absent, and dependency rows
  that match nothing, stay silent by design. Do not flag that silence as a bug.
- The data model. A rename, arity change or new meaning of an extensible predicate should update the
  default model and `template/` together. There is no external consumer yet (see the project skill),
  so this is about the repo staying consistent, not about breaking base-sdk.
- Source-line scanning (`source_lines.qll`, `gen_srclines.py`). Keyword lists, line ranges and path
  normalization (Windows separators too) must agree between the generator and the QL that reads its
  rows.
- Constant-time and erasure modelling. The variable-time cases modelled are `==`/`!=` on secrets, the
  early-stopping adapters (`all`, `any`, `position`, `find`, `contains`, `starts_with`, `ends_with`)
  and a missing `ct_eq`. `zeroize_flat_type` and similar wipes are sound only in the narrow case the
  query spells out. `Copy` matters in the data flow (a move leaves the original behind), not as a rule
  of its own. Check the PR's own logic within this model; asking for wider coverage is out of scope.
- Query metadata. `@id`, `@kind`, `@precision`, `@problem.severity` and `@tags` drive code scanning
  and alert identity; a change should be deliberate and consistent across the queries.
- Dependency pins. A `codeql/rust-all` bump should compile and pass the tests; it is not suspect
  beyond that.

## Tests

Once the base has inline-expectation tests, a rule change should come with a test case for both the
reported and the not-reported side. A missing test is a suggestion at most. If the PR's claimed
behaviour is actually wrong, report that defect itself.

## Things Not To Flag

- The stub README; documentation is in progress.
- Commit subjects without a scope, or with the `zeroize`/`subtle` scopes once `conventions.yml`
  allows them; the conventions check enforces this.
- The `ql/redundant-import` and `ql/missing-security-metadata` lint exclusions already in
  `contrib/ql-lint.qls`.
- base-sdk's own CodeQL copy differing from this repo.
