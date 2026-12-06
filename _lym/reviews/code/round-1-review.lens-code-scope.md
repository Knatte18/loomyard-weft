```yaml
lens: code-scope
outcome: reported
```

**Lens code-scope: tracing the amendment's changes to the board entry's goal points.**

The record holds no `Added after Discussion` entries, so the board entry's `## Goal` sets the decisions. Only the change made since the settle is traced. The merge `02f7784d0` only brings in the parent's ratchet numbers in `cmd/lym/filelength_test.go`, so it is left out.

Per change:
- **C1: `CommentLintExtensions` added to `intentionallyNil` in `internal/battencli/wire_seams_test.go` (commit `023878b7c`).** This edit is forced by G2. The settled side added the `shedrecipe.Env.CommentLintExtensions` seam as part of moving the comment lint onto the row, and the seam test lists every seam batten leaves nil.
- **C2: smoke-pair template copy and bad-reed fold in `internal/loomcli/smoke_helpers_test.go` and `smoke_prebootstrap_integration_test.go` (commit `81d2d5843`).** This change traces to no goal point. No traced change forces it, and no commit in the range carries a `Pattern-Departure:` trailer for it.

Per decision:
- **G1, find where each "lym's own Go tooling" exemption runs:** no change in the amendment. The settled side builds it.
- **G2, code that runs on any hub reads the row and its exemption goes:** C1, as a forced edit. The settled side builds the rest.
- **G3, a lym-only exemption keeps a `Why` naming where it runs:** no change in the amendment. Settled side.
- **G4, check the rest of `tierrun.go` for a `go.mod` read:** no change in the amendment. Settled side.
- **G5, go-kind exemptions are reached only when that kind is chosen:** no change in the amendment. Settled side.
- **G6, the change description reports which exemptions stay and why:** no change in the amendment. Settled side. C2 adds a section to `_lym/landing/summary.md`, but that section reports the fixture work, not the exemptions.

Findings:

1. **LOW, scope: `internal/loomcli/smoke_prebootstrap_integration_test.go` and `internal/loomcli/smoke_helpers_test.go` (commit `81d2d5843`).** The diff moves the wired-pair fixture onto a hubforge template and merges `TestLoomResumeReconcilesTheHubConfigBeforeArming` into `TestLoomFailedReedUpRefuses`. No goal point of the board entry asks for either change.
   - **Evidence:** the board entry's `## Goal` names only the literal-scan exemptions, the rest of `tierrun.go`, go-kind reachability and the change description (`_lym/discussion/decision-record.md`, `## Goal`).
   - **Why it is not forced:** `_lym/landing/summary.md`, section "Fewer fixture builds in `internal/loomcli`'s smoke tests", justifies the change by the package already sitting at its time limit on a loaded machine. That is a property of the package before this task, not something an edit traced to a goal point made stale. The diff did not add the slow tests.
   - **Departure trailer:** none. The commit message of `81d2d5843` carries no `Pattern-Departure:` line.
   - **Fix:** either hand it to the run's parent, who rules whether the time-budget work stays with this task or becomes a board note for a task of its own, or drop it from this branch. It is test-only, and whether it can be dropped depends on the gate's time limit for `internal/loomcli`, which the summary says was raised to 150s in the hub's test config.

Tool calls: none. My inherited context already held the interdiff, the commit messages, the board entry and the summary.

Throwaway repositories created: none.
