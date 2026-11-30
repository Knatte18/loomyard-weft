```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions.** The record has no `Added after Discussion` entries, and its `## Decisions` section is empty. That leaves the two goal points under `## Goal`:
- **G1:** find the gate slot count that cuts slot waits without slowing each test run by contention, and set the hub's value to it.
- **G2:** let `Finalize` skip or narrow its full test gate when the run's verify gates already passed on the same tree and the parent did not move.

**Per change:**
- **C1** narrows the landing gate in `internal/landingshed`. It covers `finalize.go` (`mergedUpToDate` and the `gateAndFix` narrowing), `verifygate.go` (`overDiff`, `treePasses`, `passedByAnotherCall` and `gateCall`'s `DiffCall`), the `doc.go` paragraph and the new `TestFinalize_GateAndFixer` table. It traces to G2.
- **C2** adds the `lym gate test --diff` flag. It covers `gatecli/cli.go`, `run.go` (both refusals), `scope.go` (`withGateScope`), `doc.go` (the verb form, scope and Scoper lines), the `cli_test.go` row, the `scopes_integration_test.go` subtest, and `gateslot/tiers.go` (`DiffFlag`, `DiffCall`). C1 forces it, because the narrowed landing call needs a flag that runs a key of scope all over the diff. It traces to G2.
- **C3** adds `verifytree.PassesOnTree`, with its `doc.go` line and the `TestVerify_PerCommandRecord` assertions. C1's `passedByAnotherCall` forces it, through the `treePasses` seam. It traces to G2.
- **C4** adds the measurement report and scripts under `docs/research/speed/gate-slot-count-2026-11-30/` (`report.md`, `extract.jq`, `overlap.awk`, `curve.awk`, `latency.awk`) and the index line in `docs/research/README.md`. It traces to G1, the "find the slot count" half.
- **C5**, commit `2634ac746`, rewraps the landing gate comments and shortens the gate test help text. C1 and C2 force it: it edits their own comments and help text. It traces to G2.

**Per decision:**
- **G1, find the count:** built by C4.
- **G1, set the hub's value:** no change in the diff builds it, and none can, since `gate.slots` lives in the hub's config store (`_bolt/_lym/config/gate.yaml`), not in this repository. The hub's history shows `slots: 3` became `slots: 2` in `43e2f22c1b`, "config: edit gate", at 2026-11-30 17:35:05. That is 40 s after the report commit `bd6899d7a` at 17:34:25, and it is the value the report names. So the ask is met outside the diff, and no scope finding stands for it.
- **G2:** built by C1, with C2, C3 and C5 forced by it.

No change traces to no decision.

**Findings**

1. **LOW, consistency:** `_lym/landing/summary.md:49` (Design decisions) says the change leaves `gate.slots` as it stands, which the hub's history contradicts.
   - The line reads "The hub's `gate.slots` value is a hub config write, so this change leaves it as it stands; the report names the value to set."
   - The hub's `_bolt/_lym/config/gate.yaml` was changed from `slots: 3` to `slots: 2` in `43e2f22c1b` at 17:35:05, right after the report commit, and now reads `slots: 2`.
   - The description therefore misstates how G1's second half was carried out: the value is already set to 2.
   - Evidence: `_lym/landing/summary.md:49`, and `git -C _bolt log -p -- _lym/config/gate.yaml`, which shows the `-slots: 3` / `+slots: 2` lines under `43e2f22c1b`.
   - Fix: change the bullet to say the hub's `gate.slots` was set to 2, the value the report names, and that the write is a hub config write outside this diff.
   - The report's own line "Set the hub's `gate.slots` to 2; it stands at 3" (`report.md:134` in diff piece 002) is a measurement-report snapshot, so it is not flagged.

Tool calls: none. My inherited context already held the decision record, every diff piece, the summary, the commit log and the hub's `gate.yaml` history.
