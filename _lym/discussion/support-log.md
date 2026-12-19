# Support log — test-cut-dobby-batten

## Interview

The session ran autonomously with no advisors; each question below was settled by an auto-pick recorded in the question ledger.

### Turn 1 — exploration

Read the board entry, the `test-cut` project, the touching entries (`dobby-pass-pause-followup-ed4690`, `dobby-pass-wave-followup-a0c69b`, `test-cut-shed`) and `lym loom peers`; no `Decision for test-cut-dobby-batten:` note exists.
`dobby-pass-wave-followup-a0c69b` depends on this task and changes battenshed and battencli after it lands; `dobby-pass-pause-followup-ed4690` touches battencli and has not started.
Read the five model commits' messages, `PATTERN-test-speed`, `PATTERN-test-stand-ins`, `PATTERN-test-isolation`, `PATTERN-test-only-code`, `PATTERN-research-preamble` and the stand-in inventory rows for the three packages.
Four explore subagents mapped dobbyengine's tests, battencli's `tier1` flows, battencli's `tier0` tests and battenshed's tests.
The `test-cut` project's `test-growth-guard` entry, left out of this read list, was read in review round 1 and grounds the no-cap pick (Q5).

Figures read on 2026-12-19:

- `lym gate report`'s `package_costs`: dobbyengine 0 git calls in `tier1` and 3 sleep seconds in `tier0`; battenshed 0 git calls in `tier1`; battencli 5462 git calls in its latest `tier1` run (neve, 14:49) and a `tier2` baseline of 4319.
- At `215fa5d7b`, `grep '^func Test'` and `wc -l`: dobbyengine 145 top-level tests in 22407 test lines, battencli 192 in 21415, battenshed 115 in 8763.

Findings that shaped the design:

- dobbyengine and battenshed make no git call in any tier; their tests are `tier0` and drive whole passes and loops through harnesses.
- battencli's 14 `tier1` flow tests already share a rig and make all of its git calls; many subtests re-assert pure judges or lower-package rules.
- dobbyengine's two `tier1` tests start nothing; its `tier0` sleep comes from the lock subtests of `TestRun_LockOwnerAndWakeups`.
- Most fakes the tests use are standing fakes the inventory lists with verdict `real` or `goes`.

### Turn 2 — design questions, each auto-picked

1. Core package or in-package pure functions? Recommended and picked: in-package (D1).
2. battencli's rig: a new one or its flow rig? Picked: the flow rig, with outliers moved in (D2).
3. Replace standing fakes with real modules now? Picked: no; kept tests reuse fakes already in use, unused ones are deleted (D8).
4. How to treat a past-bug test given the entry's "delete" and the test-economy rule's "keep if it broke before"? Picked: keep as a row only when critical (D6).
5. Add a cap test as fabric did? Picked: no (auto-mode assumption).
6. Measure figures how? Picked: `package_costs` git calls and test line counts (D10).

### Turn 3 — lens review

Six lens forks returned reports; none was missing.

- bound-breaker, BLOCKING, D6 wording vs `PATTERN-refusal-way-forward`: fixed; a kept test reaching a refusal asserts its message and way forward, and only refusal pins another kept test reaches go.
- walkthrough BLOCKING and bound-breaker MEDIUM, D9 fresh-start lock wait is the lock package's constant: fixed; the fresh-start wait becomes a field beside the re-exec one, both refusals stay in the loop flow, and the sleep criterion compares to the measured 3 seconds.
- interactions F1/F2, walkthrough, bound-breaker 5 and existing-paths 2, D2 criterion vs the guard's receiver fake and dobbyengine's external relay flow: fixed; battencli gets a `tier0` rig for the receiver fake, dobbyengine keeps `export_test.go` and the relay flow's creel fake, and the criterion names them.
- bound-breaker 3, D8 "listed fakes" broken by an unlisted creel fake: fixed; the bound now reads fakes the package's tests already use.
- walkthrough, catch-up rows would hand-build other modules' errors: fixed; D1 rules take package-declared kinds, and a flow proves the mapping.
- interactions F3, F4, walkthrough, bound-breaker 4 and existing-paths 3 and 4, D10 sources: fixed; before figures named with source and time, the after figure read by slug, dobbyengine reports no `tier1` test, the hub-copy count added as a figure peers cannot move, merged-in tasks named; the wrong claim about cost lines removed.
- walkthrough, D3 "exported surface" does not fit unexported passes: fixed; D3 names the pass and loop entry points.
- existing-paths 1, PATTERN backgrounds cite tests the cut deletes: fixed; Scope takes those citations in, a Review criterion checks them, and the notes name the files.
- existing-paths 5, `docs/benchmarks/test-redundancy.md` goes stale: rejected; it records one run at a point in time and is not claiming to stay true, and a regeneration runs tests outside the gate.
- board-scope 1 and 2, inventory handling and the cap test differ across `test-cut` peers: kept the picks and raised both as parent questions in Open risks.
- leanness 1, rationale repeating rejected alternatives: fixed; D1, D4, D6 and D8 rationale trimmed.
- leanness 2 and 3, measurements and board context in Constraints: fixed; moved to Turn 1, with the figures D9 and D10 need kept inline.
- leanness 4 and 5, Auto-mode assumptions and Scope Out repeat decisions: fixed; both cut to what no decision says.
- leanness 6, tier-purity note: fixed; cut.
- leanness 7, open risk already handled by D6: fixed; cut.
- leanness 8, `tiergate.Require(t, 0)` citation shape: fixed; respelled.

## Rejected alternatives

- A `dobbycore` or `battencore` package: no tier gain, since dobbyengine and battenshed make no git calls, and it would need a new PATTERN entry like `PATTERN-loom-core`.
- Replacing every standing fake with the real module over a `hubforge` hub: pushes the `tier0` flows to `tier1`, raising git calls against the project's aim, and the inventory's target for dobbyengine's pass fakes is `internal/beamcli`, which `test-cut-cli-misc` owns.
- A per-package cap on top-level tests or fixture calls, as `TestEngineTests_StayWithinTheBuilderCallCap` in fabric: the `test-cut` project's `test-growth-guard` entry adds a gate baseline of each package's top-level test and subtest count, which this cut lowers once it lands.
- Editing the inventory tables to strike deleted fakes: `PATTERN-research-preamble` has a change that acts on a study update its preamble and index entry and leave the rest as it was.
- Keeping dobbyengine's real-lock subtests as they are: their fixed holds of up to 600 ms are `time.Sleep` calls the package's `tier0` sleep time counts, and the two fresh-start ones wait `lock.ProbeGrace`, a production duration `PATTERN-test-speed` bars; their rules stay as loop-flow steps (D9).
- Dropping the fresh-start lock refusal from the loop flow: leaves a rule untested.
- Asserting only Go-filled values of a refusal: `PATTERN-refusal-way-forward` asks a test that reaches a refusal to assert its message and way forward.
- Regenerating `docs/benchmarks/test-redundancy.md`: a measurement report of one run, and its run sits outside the gate.

## Review rounds

_No rounds yet._

## Question ledger

- Q1 (auto-pick): rules move into unexported pure functions in their own package, not a core package. Resolved, D1.
- Q2 (auto-pick): battencli's `tier1` rig is `internal/battencli/flowrig_integration_test.go` with a small `tier0` rig beside it; dobbyengine and battenshed get one `rig_test.go` each. Resolved, D2.
- Q3 (auto-pick): no standing fake is replaced; kept tests reuse fakes already in use. Resolved, D8.
- Q4 (auto-pick): a past case survives as a row only when it guards something critical. Resolved, D6.
- Q5 (auto-pick): no cap test, since the `test-cut` project's `test-growth-guard` entry plans a gate baseline of each package's test count. Resolved as an auto-mode assumption; raised to the parent in Open risks.
- Q6 (auto-pick): figures are test lines, top-level test counts, battencli's hub copies and `tier1` git calls from `package_costs`. Resolved, D10.
- Q7 (auto-pick): the two dobbyengine `tier1` tests become `tier0`; battenshed's child-process test stays `tier1`. Resolved, D4.
- Q8 (auto-pick): the loop's fresh-start lock wait becomes a field so no test waits the lock package's probe grace. Resolved, D9.
- Q9 (open, for the parent): whether `test-cut` members edit the inventory tables, and whether each adds a cap test. In Open risks.
