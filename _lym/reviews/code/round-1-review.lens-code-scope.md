```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the decision that asks for it, and every decision to what builds it (lens `code-scope`).

**Changes to decisions**

| # | Change | Traces to |
|---|---|---|
| 1 | `flowwalk_test.go` is new. Helpers move there from `takeover_test.go`, and `walkFlow` and `checkFlowEnds` are added | Goal: helper file with one walk driver |
| 2 | Walks of cleanup, remote warp, removal, teardown child, records landing and add rebuilt on `walkFlow` | Goal: one walk driver |
| 3 | Add, preflight, checkout, clone flow and rules, commit, reconcile and records layout tables trimmed | Goal: small tables at a row per outcome |
| 4 | Warp binding, housekeeping, health and hub workspace tables trimmed | Goal: same |
| 5 | Clean reason, code tip, correspondence, exclude lines, junctions, origin record, pair branch, fast-forward dirt, trailer, tree anchor and worktree list trimmed | Goal: "other small tables" |
| 6 | `answer_test.go`, `clonechecks_test.go` and `namesets_test.go` deleted; tests of kept code tips, blank markers, anchor join and transport identity gone | Goal: other small tables; D7's "Goes" list names most of them |
| 7 | `CodeHasOrigin` removed, with its engine assignment and its use in `pairbranch_test.go` | Goal: both fields gone |
| 8 | `SeedDropped` removed, with two expectations in `replay_test.go` | Goal: field gone; the test edit is forced |
| 9 | `1eabf51a1`: three stop rows now call the refusal rules themselves | Added entry "Two additions to the keep rule D2" |
| 10 | Parent refusal rows kept, although D7 lists them as going | Same added entry; the change description names the risk |

No change is unrequested. No production symbol is added, and no `fabricengine` test file changes.

**Decisions to changes**

| Decision | Built by |
|---|---|
| Helper file with the one walk driver | 1, 2; one equivalent loop is left (finding 3) |
| Small tables at a row per outcome | 3–6. The untouched housekeeping, `TestPrimaryWeftBranch`, `NewPairAnchor` and `HeadAnswerKept` tables already hold a row per outcome |
| Two fields gone, one engine assignment | 7, 8 |
| No production symbol added | Held |
| Added: wait for the fault study | Nothing to build here |
| Added: ten parts in place of fifteen | C1 alone. Push, pull, replay, Bolt, merge, removal and takeover tables, `TestTakeoverSlugs` included, are left to later parts |
| Added: two additions to D2 | 9, 10; missed for two refusals (findings 1 and 2) |

**Findings**

1. **MEDIUM, scope, `internal/fabriccore/cloneflow_test.go:225` (stop table): a clone's refusal of an invalid shortname lost its only row.**
   - The base row `InvalidShortnameAheadOfADifferingRecord` set `ShortnameErr`. No row sets it now, and the change description and commit messages do not name the loss.
   - The added D2 entry asks for a kept test that drives the same refusal through the same verb. My searches found none: `internal/fabriccli/cli_refusals_test.go:33-72` has no such case.
   - The value is what the clone records on the board (`cloneflow.go`, `ActionShortnameWrite`). If `cloneShortnameStop` stopped asking, a bad shortname could be recorded, which is the entry's fifth risk. I did not read the write's runner, so I can't say whether it validates again.
   - Evidence: `internal/fabricengine/cloneflow.go:218-222` sets the error; `cloneShortnameStop` in `internal/fabriccore/cloneflow.go` returns it.
   - Fix: add a `ShortnameErr` row to the `stops` table.

2. **MEDIUM, scope, `internal/fabriccore/junctions_test.go:40`: the wiring refusal of an unresolved junction target lost its row.**
   - `UnresolvedTargetStops` over `JudgeJunction` is gone. `RemovalWithUnresolvedTargetStops` covers `JudgeJunctionRemoval`, which is another rule under another verb.
   - A search of the test files for the refusal's text finds only the removal row. The checkout flow at `broadflows_test.go:612-626` drives the real-directory stop, not this one.
   - The `Loosened-Check` line for `TestJunctionRules` says only that stops guarding a real file or directory keep their rows.
   - Without this stop, a dangling link would compare equal to the empty target and be kept, and a real `.lym` would be adopted into a target that does not resolve (`internal/fabriccore/junctions.go`, `JudgeJunction`).
   - Fix: restore that one row.

3. **LOW, scope, `internal/fabriccore/teardownjob_test.go:158`: the `SettleGonePair` loop is still its own walk driver.**
   - It records the phase, fills facts on a read, and ends a list at a failed action, as `walkFlow` does. D7 asks that walk drivers differing only in names become one helper.
   - The loops in `pushside_test.go:257` and `removal_test.go:86` differ in behaviour (injected read failures, a separate refusal result), so they are not part of this finding.
   - The later merge and teardown part owns this file's tables, so leaving the loop to that part is also defensible.
   - Fix: walk it with `walkFlow`.

**Tool calls (5)**
1. Listed all top-level tests in `internal/fabriccore`: my context had file names only.
2. Searched tests for the removed refusal texts and read `broadflows_test.go:596-650`: needed to see which kept tests drive those refusals.
3. Read the housekeeping, primary branch, new-anchor and head-answer tables: the diff leaves them alone, so my context lacked them.
4. Read `cli_refusals_test.go` and searched for shortname tests and the base's `ShortnameErr` rows: needed for finding 1.
5. Searched for callers of `ValidateShortname` and read `cloneflow.go:205-228` in the engine: needed to see where the error is set.

I created no throwaway repository.
