```yaml
lens: interactions
outcome: reported
```

Interactions lens: checking each pair of decisions in the decision record that act on the same state, and each acceptance criterion against the decisions it touches.

**Pairs checked**
- D2 staging × D2 "Each stage counts as a moved function with its own tier0 table test" × D1 criterion "no more top-level tests": held. shedadapters deletes far more tests than staging adds.
- D2 unstageable-rule clause × D5 "Deleted" first bullet: broken (F-a).
- D2 `sheddriver` bullet × D2 general move rule × D5 "case past one row per branch": broken for the wake-stamp cases (F-b).
- D2 `sheddriver` bullet × D4 `sheddriver` flow × D5: broken for seam-call order and the hand-over ordering (F-c).
- D2 red-first rows × D4 `loomshed` tier1 red-first table: broken for the prose-diff cases (F-d).
- D2 "Bound" × the `Review: D2` criterion: held.
- D2 rule move × Constraints `PATTERN-file-length` and the ratchet: held.
- D3 rig × D5 helper deletion: held.
- D3 "no new kind of stand-in" × D2 "row builds own fact struct": held.
- D4 `shedengine` tier1 "three takeover tests D5 keeps" × D5's kept list: held. The three tier1 ones (`TestTakeOverRun_KeepsTheStatusFileBytes`, `TestRejectedRecordsPush_ReadsTheTakeover`, `TestReturnToPreviousTransition`) all sit in `takeoverrun_integration_test.go`. The other two kept tests are tier0.
- D4 `shedverbs` × D5 envelope keeps and the beat case: held.
- D4 tier-sitter flow × D4 criterion: held.
- D6 × D7, before figures (copy step and fallback): held.
- D6 × D7, after figures: broken (F-e).
- D6 "0 after, no tier1 test" × D7 "after from last whole-package call": held. A package with no tier1 test is not in `{test_targets}`, and D6 covers it.
- D6 sentence structure after the F6 fix: broken as text (F-f).

**Findings**

F-a — MEDIUM, consistency, `_lym/discussion/decision-record.md:51`
- Summary: D2 says an unstageable rule "keeps the test that proves it today, which D5 does not delete". D5's first "Deleted" bullet (line 124) does delete a narrow test whose rule "a flow of D4 covers", and D5's "Kept" list has no carve-out. D4's Bouncer flow "through escalation to a settle" (line 90) passes through such rules. Under D5 as written the test goes, and the `Review: D5` criterion (line 235) accepts a D4 flow as its holder, so D2's promise is not enforced.
- Evidence: decision-record.md:51, :124, :235.
- Fix direction: add the unstageable-rule test to D5's "Kept" list.

F-b — MEDIUM, design, `_lym/discussion/decision-record.md:70-71`
- Summary: D2's `sheddriver` bullet sends the wake-stamp cases to rows of "the functions that compute its facts, such as the repair count and the last re-step". The wake rule is not in those functions. It is caller glue in `drive.go`:
  - lines 780–786: `facts.RepairCount = repairCount(...)`, then `if facts.RepairCount > 0 && d.deps.CompletedWake != nil { ... stamp.Sub(last) >= wakeRestartGap`, plus the error branch "a failing wake read leaves the count".
  - So rows of `repairCount` and `lastRestepAt` cannot reach the 11-minute, 5-minute, second-crash and failing-read cases (drive_test.go:417–443).
- The bullet also files this as an already-pure rule that "only gains rows", so no D2 move is asked for. D5's "case past one row per branch" then lets those cases go with nothing holding the wake rule.
- Evidence: internal/sheddriver/drive.go:780-786; driverules.go:271-292; drive_test.go:408-443.

F-c — MEDIUM, design, `_lym/discussion/decision-record.md:112-115` (carries the seam-order part of round-1 F3)
- Summary: The D4 `sheddriver` flow asserts settle records, what a hand-back leaves on disk, and the nil rows. It names no assertion of the seam-call order (`wantCalls`). Its paths (re-step, tackler, arbiter, hand-back) also leave out the hand-over, whose notice → lock release → spawn order `TestGoDriver_Settle` pins (`wantOrder`; case "a changed build records the hand-over, parks, notifies before releasing the lock, spawns and exits", drive_test.go:745).
- D2 moves that case to a `decideDrive` row, which returns only `driveActionHandOver` (driverules.go:329-330). The ordering lives in the loop, not the rule, and D5 deletes the case as one past its branch row.
- Evidence: drive_test.go:273, :289-290, :745; driverules.go:329-330.

F-d — MEDIUM, consistency, `_lym/discussion/decision-record.md:99-100`
- Summary: D4 lists the red-first tier1 cases that need real git as exactly "the hold ... and the final on the held tree", and moves "per-label verdict, record and exit-code cases" to D2 tier0 rows.
- The prose-diff cases fall in neither group:
  - "a diff from the merge base that changes only prose passes" (redfirstgate_test.go:82)
  - "a diff that changes code beside prose still runs the check" (redfirstgate_test.go:90)
- Both are decided over `gitrepo.ChangedPaths(base, "HEAD", ...)` (redfirstgate.go:212) with commits made per row (redfirstgate_test.go:254-256). Whether they become a tier0 row over a staged changed-paths fact, or stay in the tier1 table, is not settled.
- Evidence: redfirstgate_test.go:82-97, :254-256; redfirstgate.go:212.

F-e — MEDIUM, design, `_lym/discussion/decision-record.md:169-171`
- Summary: D7 takes the after figures from "the run's own last whole-package `tier1` call" and counts a cost only when its row was measured after that call's start. It gives no fallback for an after call that measured nothing.
- `lym gate test` carries a tier whose last green run covers the unchanged tree. D7 itself says a carried record holds no costs, and the package-level `(cached)` path also leaves no cost.
- So a last call made after an earlier green tier1 call over the same tree yields no after row, and D6's after ≤ before check (`D6` criterion, line 239) has nothing to compare.
- `lym gate test --help` offers `--no-carry`, "run every tier of the call even where its last green run covers the unchanged tree". D7 does not ask for it, or for any other way to force a measured after call.
- Evidence: decision-record.md:169-175, :239; `lym gate test --help` line 41; internal/gatecli/counters.go:385.

F-f — LOW, consistency, `_lym/discussion/decision-record.md:154-155`
- Summary: The F6 fix closed line 154 with a full stop, and line 155 opens "and a CPU time the gate finds past its allowance ...". That orphans the CPU-time clause as a fragment, though its meaning stays readable.
- Evidence: decision-record.md:154-155.

**Tool calls**
- grep of `CompletedWake`, `lastRestepAt` and `repairCount` in sheddriver production files: to find where the wake-stamp rule lives. My context held only `driverules.go`'s functions, not `drive.go`'s caller.
- grep of the seven `shedengine` test names with their `tiergate.Require` lines: to match D4's "three takeover tests" to D5's kept names and their tiers. My context held neither the files nor the tiers.
- `lym gate test --help`, filtered for carry and cache: to check whether a carried or cached after call can leave D7 without a figure, and whether a flag forces a run. My context held only `gate report`'s help.

No throwaway repositories were created.
