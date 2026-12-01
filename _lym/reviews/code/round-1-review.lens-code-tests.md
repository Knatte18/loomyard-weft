```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or changes, the test row that would fail if it broke.

**Per behaviour, the test that pins it:**

1. **`--gate card` plans a guard step that runs guard tests outside the cards' packages, limited to the kept tiers.**
   Pinned by `scopes_integration_test.go:571-593`, "--gate card runs the cards' packages alone and the guard tests of its own tiers…".
   With the card key at tier0, `guardInvocation` runs and the new tier1 `TestTierOneGuard` is left out (`:579`).
   The row at `:553-554` adds a second check: with the card key at [0,1] and no covering, the step runs both a tier0 group and a tier1 group.
2. **The `scanGuards` filter on `sc.guardTiers` drops a guard of a tier outside the list.**
   Pinned by `:579`: the `wantArgs` there has no `TestTierOneGuard` invocation.
3. **`--guards` on a card call sets `guardTiers` to nil, so the step takes every tier.**
   Pinned by `:593`, which expects `[]string{"./guardpkg", "-run", "^(TestTierOneGuard)$"}`.
4. **The stderr line names the guard tiers.**
   Pinned by `:584`, which expects the exact line "…and the guard tests of tier0; --gate batch runs … every guard test".
   The `--guards` wording ("every guard test") has no assertion.
5. **`runTiers` adds the tiers a kept tier covers to `guardTiers` (the "or they cover" part).**
   Not pinned.
   The only card-gate call with a covering tier config would be under `writeCardKeys(true)`, but after that call (`:556-557`) the test runs only `--gate batch`.
   The template's card key lists tier0 alone.
   If `runTiers` were reduced to `keptTiers`, `guardTiers` would become [1] and the tier0 guards would drop silently, and no row would fail.
6. **The `runTiers` extraction inside `skippedInside`.**
   Pinned by the existing "a computed scope runs an impacted package's guard in the guard step unless a listed tier is or covers its tier" (`:683-694`), which covers both the covering and the non-covering case.
7. **The vet step and the guard step under `--gate card`.**
   Pinned by `:900`, which now expects `guardInvocation` after the vet runs.
8. **The raw link-call scan in `internal/fslink`.**
   Pinned by `TestFslinkOnly_FixtureTrees` (`internal/fslink/linkcalls_enforcement_test.go`), moved verbatim with every row kept: Symlink, Link, aliased import, dot import, and the negatives.
   The guard itself, `TestFslinkOnly_NoRawLinkCalls`, runs against the real tree.
   Dropping `//lym:only` is a marker change, not a behaviour that needs its own test row.
9. **Prose in the stencils, spec, PATTERN files, `doc.go`, help text and template.**
   Exempt as static prose.

**Findings:**

- **MEDIUM**, class `design`.
  Location: `internal/gatecli/scope.go:283` (`runTiers(cfg, keptTiers(cfg, request))`), test gap at `internal/gatecli/scopes_integration_test.go:556-557`.
  Summary: no test row covers the card gate's guard step taking the guards of a tier that a kept listed tier covers.
  The diff adds this behaviour, and the doc, help and commit message all state it ("the tiers its listed runs are or cover").
  Evidence: the only covering config, `writeCardKeys(true)` at `:671`, is followed by a `--gate batch` call alone.
  Fix: after `writeCardKeys(true)`, add a `--gate card --card 1` call and assert the tier0 guard group (`./consumer ./guardpkg -run ^(TestConsumerTierZeroGuard|TestGuard)$`) besides the tier1 one.
- **LOW**, class `design`.
  Location: `internal/gatecli/scope.go:281-287`, test at `internal/gatecli/scopes_integration_test.go:592-593`.
  Summary: the new `--guards` branch of the stderr line ("runs the cards' packages alone and every guard test") has no assertion.
  The `--guards` row checks only the invocations.
  Evidence: `:593` calls `wantArgs` alone, with no `stdout` check.

Tool calls:
1. Read `scopes_integration_test.go:543-560, 640-700` and the `writeCardKeys` definition. My context held only the diff hunks, not the subtest's setup and config.
2. Read `scopes_integration_test.go:868-900`, grepped the test files for card-key configs and the `guardInvocation` definition, and searched for watched guards. This was to find any other `--gate card` row under a covering tier, which the manifest did not include.
