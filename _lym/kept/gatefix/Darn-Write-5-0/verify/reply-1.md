Fixed:

- `internal/langtable.TestParse_RefusesAMalformedTable/AnUndeclaredFormatterKind` (commit 64e99309c):
  the case used `rustfmt` as its undeclared formatter kind, and `rustfmt` is now a declared kind.
  It now uses `clang-format`; the assertion, that `Parse` refuses an undeclared kind and names it, is unchanged.

`lym gate test --gate darn-write` exits 0.
It skipped `TestNextestJUnitContract` because `cargo` is not on PATH.

Nothing left unfixed.
