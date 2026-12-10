# Support log — ts-loomcli-collapse

## Interview

The session ran autonomously; no operator answered. Each turn below is the writer's own research or pick.

### Turn 1 — the entry and the board

The entry asks for every tier1 and tier2 group of `internal/loomcli`, the decisions that move to tier0, the flows that remain,
what `internal/landingshed` proves, the rig, and the split into tasks.
No `Decision for ts-loomcli-collapse:` note exists.
Peers: `ts-cmdlym-one-parse` (Finalize) edits the same study preamble and index; `held-notice-during-answerer` touches `internal/autonomyengine` only.
`ba53a2d4d` already acted on ranks 2 and 5: the pusher is killed at once, the parent push tests became one flow, single-seam tests share hubs.

### Turn 2 — explore subagents

Four sonnet readers answered:
what `internal/landingshed` proves against each queue phase;
an inventory of the other tier1 and tier2 groups with their rigs;
the fabric redesign's test shape and the binding PATTERN rules;
the parent push and local landing coverage against `internal/runpusher` and `internal/landingshed`.
Main findings: `internal/landingshed` holds the queue rules as tier0 pure functions and the Finalize flow over standing fakes, never a queued flow over real git;
`TestDecideParentPush` holds the parent push decisions at tier0;
`internal/loomcore` imports the standard library alone;
PATTERN-test-stand-ins forbids new fakes of a seam another module fills.

### Turn 3 — baseline call

One tier1 call: 92.9 s at load 28.9, beside `ts-cmdlym-one-parse`'s tier2 run, so it says only where the time sits.
`TestParentPush_FlowOverOneHub` 66.6 s, the twelve slowest queue tests 30.5 to 53.9 s, `TestLocalLanding_FlowOverOneHub` 38.0 s,
`TestFinalize_IndexRowOverRealParents` 19.4 s, `TestFinalizeQueue_FailureFlow` 16.6 s, and no other test above 12 s.
The fold of rank 5 made a long serial chain; this led to D1's longest-test bound and D5's split.

### Turn 4 — picks

Auto-picks are in the question ledger.

### Turn 5 — lens review

Every fork returned a report. Extra research: `internal/hostwait/hostwait.go`'s `HostOf` returns no host for a local path, file URL or loopback host, so split parent push flows share no backoff (recorded in D5).

- interactions 1, D2 against D4 critical guards: fixed; D2 keeps one real-git step per critical effect kind, D4's loss list names the rest.
- interactions 2, D1's split against D4/D6 fixed counts: fixed; D4 and D6 split as D1 requires, and each task holds the bound (D11).
- interactions 3, tasks 1 and 2 skip the preamble: fixed; each task makes its own D10 update.
- interactions 4, D3 bound overclaims: fixed; only the caller runs over real git, a cut branch runs only in tier0 rows.
- interactions 5, dirtied parent both kept and lost: fixed; the step left the lone-landing flow as a second case of the "nothing moves" kind.
- interactions 6, miss under load undefined: fixed; a call overlapped by another gate run is made again.
- interactions 7, template size against registrations: fixed; D4 names one registration per flow start state, and D1's trace count covers template builds.
- bound-breaker 1, loss claims tier0 rows that do not exist: fixed; D4 names the rules D3 extracts and the I/O failure lost outright; the failed entry removal is a step of the lone landing flow (round-1 review F9).
- bound-breaker 2, 6 s bound not measurable: fixed; a `-run` call alone per test above 6 s.
- bound-breaker 3, baseline "no other test above 12 s" false: fixed; the per-test figures moved here, corrected.
- bound-breaker 4, D10 status clause: fixed; the status stays as the parent branch has it.
- bound-breaker 5, flows add no run against template size: fixed with interactions 7.
- bound-breaker 6, D8 helper gap: fixed; the bound names helpers.
- bound-breaker 7, gate-status read races: fixed; overlap read from the gate run records over the call's span.
- walkthrough 1, D4 against D7 on adding runs: fixed; D7's pair-adding clause excludes the queue flows.
- walkthrough 2, D4 against D1: fixed with interactions 2.
- walkthrough 3, critical guards: fixed with interactions 1.
- walkthrough 4, "alone" measurement: fixed with bound-breaker 2.
- walkthrough 5, D3 bound: fixed with interactions 4.
- walkthrough 6, stencil path: fixed; D7 names `stencilkit.Seed` in the queue hub as the path replaced.
- walkthrough 7, D6 env-var mechanism: fixed with existing-paths 1.
- existing-paths 1, most `t.Setenv` variables are read in process: fixed; D6 states the 1 s bound and settles the mechanism: each `t.Setenv` step stays a serial test of its own, never folded with another.
- existing-paths 2, D10 status: fixed with bound-breaker 4.
- existing-paths 3, stencil path: fixed with walkthrough 6.
- existing-paths 4, machine-wide backoff coupling: fixed; researched, local origins have no host, recorded in D5.
- board-scope 1, D10 status against landed `74d48ec`: fixed with bound-breaker 4.
- board-scope 2, stale peer risk: fixed; the line is gone, `ts-cmdlym-one-parse` landed.
- board-scope 3, D5 and D6 state no loss: fixed; D5 names the steps cut and kept and its loss, D6 says the fold cuts only the steps whose rules move to `internal/loomcore` under D3 (round-1 review F8).
- leanness 1, leave-out causes bullet: fixed; cut, `relevant.md` holds the pointer.
- leanness 2, "alone" against "same calls": fixed with bound-breaker 2.
- leanness 3, PATTERN restating bullets: fixed; cut, D3 cites the stand-in rule.
- leanness 4, baseline per-test figures: fixed; moved to Turn 3, Constraints keeps the before figures.
- leanness 5, duplicate loss risk: fixed; the risk keeps only the wiring-regression point.
- leanness 6, peer risk bullet: fixed with board-scope 2.
- leanness 7, auto-mode restates figures: fixed; it cites D1.
- leanness 8, D7's test-support sentence: fixed; cut.

## Rejected alternatives

- **Keep the queue phases and only share templates.** The study's figures put the cost in the runs added and Finalize calls made, not in hub builds; template sharing alone leaves most of the 21,137 git processes.
- **Move the queue phases to `internal/landingshed` as flows over fakes of its seams.** PATTERN-test-stand-ins forbids a new stand-in for the modules that fill those seams.
- **Move the queue phases to `internal/landingshed` as flows over real git.** The cost moves package but stays in a gate run; `internal/landingshed` would need `internal/loomcli`'s wiring to drive them.
- **One flow per family regardless of length.** The baseline shows a fold into one serial flow can become the package's longest test.
- **Move every pure function in `internal/loomcli` to `internal/loomcore`.** Ones already tested at tier0 gain nothing; YAGNI.
- **One task for the whole change.** It would put three reviewable changes on the same test files into one review.

## Review rounds

_No rounds yet._

## Question ledger

- Resolved, auto-pick: the targets "with room" are 12 s tier1, 25 s tier2, alone; about 20% under the operator's targets, at the study's noise level.
- Resolved, auto-pick: the longest tier1 test bound is 6 s alone, half the tier1 target, so two such tests in parallel still fit.
- Resolved, auto-pick: four queue flows as the study's rank 3 names, with the critical guards of D2 kept as steps.
- Resolved, auto-pick: a builder-call cap as `internal/fabricengine` has, at the count the change leaves.
- Resolved, auto-pick: the work splits into three tasks in a chain; the operator makes them.
- Resolved, research: `internal/landingshed`'s tests drive no queued Finalize over real git; recorded under Constraints.
