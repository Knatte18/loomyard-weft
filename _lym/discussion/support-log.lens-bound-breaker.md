```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked the record's claims, bounds and premises about existing code to see which hold.

**Findings**

1. **MEDIUM — D1 rationale, support log Turn 1: the "103 of 113 named in a durable doc" premise is false.**
   - Evidence: the writer's grep searched all of `docs/`, including the measurement data under `docs/research/` and `docs/benchmarks/`. With those two directories left out, only 14 of `cmd/lym`'s 113 top-level tests are named in `pattern/`, `PATTERN.md`, `contracts/`, a `doc.go` or the other docs.
   - Consequence: the rationale for "fold only" and for keeping names rests on a wrong figure.
   - D6's keep rule ("every `//lym:guard` test stays, under its name") still stands on its own ground: the guards enforce PATTERN entries. Its tie to doc citations does not.
   - The writer's own uncited-list output showed it: the count was cited as 103, yet the check ran over research data files.
   - Fix: restate the rationale as "the guards are the tests of PATTERN entries", or give the durable figure of 14.

2. **MEDIUM — D6: three of the four scanner folds pair a support file with its only test.**
   - Evidence: `cmd/lym/gitkitspawn_test.go` (23 lines), `cmd/lym/tmuxkitspawn_test.go` (18) and `cmd/lym/treesitterlink_test.go` (112) hold no `func Test`. Each scanner has exactly one self-test: `TestGitkitSpawnReference`, `TestTmuxkitSpawnReference` and `TestTreeSitterLinkFindings`.
   - The fourth pair is different. `cmd/lym/tiersleep_test.go` holds `TestTierSleep_FlagsLongLiteralSleeps` as well as the scanner, and `cmd/lym/tiersleepforms_test.go` holds `TestFindLongLiteralSleep_DetectsAllArgumentForms`. So that fold does merge two tests.
   - Merging a test into a scanner file turns that file into a tier-naming test file. `pattern/PATTERN-test-speed.md` pins the set as "defined once in `cmd/lym/gitkitspawn_test.go`" and the chain search as living in `cmd/lym/treesitterlink_test.go`.
   - Consequence: those three folds remove no test and risk moving a location the PATTERN background cites.
   - Fix: drop them from D6, or say only that each scanner keeps one table, which it already has.

3. **MEDIUM — D7 and its acceptance criterion: `internal/orchengine` has no `tier1` test file, so its `tier1` row never exists.**
   - Evidence: `grep -l 'Require(t, 1)' internal/orchengine/*_test.go` returns 0 files.
   - The "before" and "after" whole-package `tier1` calls start no test binary for it, since `{test_targets}` holds only packages with a test of the tier. `lym gate report` then has no `tier: 1` latest entry for it.
   - The criterion demands `tier1` git calls and processes "per package". The record names only `lymnet/farmserve` as the exception.
   - Fix: state `internal/orchengine` as "no tier1 tests" too, or have D7 read the package's `tier0` row for it.

4. **MEDIUM — Open risks, `test-growth-guard`: "the net count falling, which the count allows" is an unchecked claim.**
   - Evidence: that entry's record holds no decisions yet. Its body counts "top-level test functions and subtests the static scan finds".
   - D2 and D4 turn tests into table rows, and D1's criterion bounds only top-level functions.
   - Counterexample: if the scan counts `t.Run` calls or literal rows, a package whose narrow tests become rows with names can hold the same or more subtests. That would fail the count gate once `test-growth-guard` lands first.
   - Fix: phrase it as a risk whose outcome depends on how that run defines its count, and bound D1's criterion by the subtest count as well.

5. **LOW — D8: one of the paths `cmd/lym/networkmodule_test.go` names is no real file.**
   - Evidence: the path it names under `lymnet/farmserve`, `lymnet/farmserve/a_test.go`, does not exist. It is a made-up source path inside that test's self-test table.
   - Consequence: "A file … `cmd/lym/networkmodule_test.go` names keeps its name, or the list follows its rename" binds nothing real for `lymnet/farmserve`.
   - Fix: drop `cmd/lym/networkmodule_test.go` from D8 and its criterion, or reword the clause.

6. **LOW — D5 against D4, `internal/driftengine`: the record says both to delete and to keep the held-lock and held-slot cases.**
   - D5 deletes "the lock and gate-slot semantics under `internal/driftengine`'s capture". D4 keeps "a held lock and a held slot" rows in the `tier1` capture and compare flows.
   - The line between drift's own response to a held lock (kept) and the lock's semantics (deleted) is not drawn.
   - Fix: name what each row asserts, for example drift's wait-or-refuse outcome only.

**Claims that held**

- **D2's bound, held:** a moved pure function holds no wait loop, so the `unboundedWaitFiles` list in `cmd/lym/daemonwakeups_test.go` stays valid. A new file outside the list is fine unless it starts a ticker, and the bound rules that out.
- **D8's ratchet rule, held:** the entry must equal the file's new length exactly. A shorter file fails with "lower the entry", and a file within the cap fails with "remove its ratchet entry". D8's wording matches both.
- **D5's kept `tier3` tests, held:** the `internal/orchcli` smoke tests are `tier3`, confirmed by `Require(t, 3)`.
- **D7's `lymnet/farmserve` claim, held:** `lymnet/testkit/testmain` holds no cost code, and the report's only farmserve row sits under the old `internal/` path.
- **D6's bound, held as stated:** "no guard loses a check" is phrased as the behaviour to keep.
- **D1's acceptance, held:** "`cmd/lym` not more lines or tests" can be met by a fold.

**Tool calls**

- Read the head of `cmd/lym/daemonwakeups_test.go`: my context held only the grep of its paths, not what the list means.
- Grepped `cmd/lym/filelength_test.go` for the ratchet rule and looked for test functions in the scanner files: the exact ratchet comparison and which files hold tests were not in context.
- Counted lines in the scanner files and grepped the reference and findings files for tests and markers: needed to see whether the D6 pairs hold one test or two.
- Recounted `cmd/lym` citations with research and benchmark data left out, and counted `internal/orchengine` `tier1` files: the writer's count had included measurement data, and D7 needed the `tier1` presence per package.
