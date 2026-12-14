verdict: fixed

## Parent changes

## Fixes

- `979791118` fixes `TestPlanLanguage_NamesARowByItsNameOrItsGlyphAlphabet/ANameNoRowCarriesIsRefused`: the subtest used `rust` as a language no row carries, and the new rust row now carries it; the subtest uses `zig` and `src/main.zig` instead, with the same assertions.
- `b55fc24be` fixes `TestBuildSettings_MatchesGolden`: the new row adds `.rs` to the source extensions the shell-edit guard covers, so the golden was regenerated with the test's `-update` flag; every changed golden line differs only by the added `rs|`.
