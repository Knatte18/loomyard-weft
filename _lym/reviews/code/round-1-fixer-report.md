---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Proposed a second pause check followed by an unconditional re-ask. The pause wait reports whether it held, so the re-ask runs only after a held pause, and the check repeats in a loop until a pass finds no pause, so a pause beginning during the re-ask is honoured too."
  - id: F4
    disposition: deferred
    reason: "The proposal carries a reservation id through LaunchRoom and Spec into Prepare and changes which reservations holdsPending and withoutPending treat as pending; that is a design call on the reservation model. The one concurrent path the review read, the operator agent, is now exempt (F1). The parent decides whether concurrent fresh launches in one task worktree need that plumbing, or accepts the gap."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: deferred
    reason: "Runner.start takes no context and no stop signal reaches a start before its strand exists (internal/shuttleengine/run.go start, waitWhileCoveredReporting uses context.Background()); the pause hold shares the gap. Closing it needs a cancel path from the verbs into Runner.start, which the parent decides to build or accept."
---

# Burler fixer-report, code round 1

## Changes

- F1, F6 (`claudeengine: fix F1, F6`): `ReserveLaunchRoom` returns admitted at once for `spec.ConfigRole == agentconfig.RoleAgent`, before any read or write; its doc comment names the operator's agent session.
  New subtest `AnOperatorAgentSessionDoesNotWait` in `TestClaude_ReserveLaunchRoom`: task worktree on auto with full usage, expects admitted and an empty ledger.
  The expected reservation's model is the literal `"opus"`.
  Red-check: with the guard disabled (`&& false`), `TestClaude_ReserveLaunchRoom/AnOperatorAgentSessionDoesNotWait` ran and failed with a refusal naming B [2] and a wait written to the ledger; restored, `git diff` empty.
  The F6 literal row was not red-checked against a wrong model.
- F2, F3 (`shuttleengine: fix F2, F3`, then `fix F3`): the wait moved into `start`'s attempt loop as `waitForLaunchClearance`, right before `r.launch`, so the fresh fallback after a failed resume and every retry ask for room with their own spec.
  The orphan sweep stays before the loop.
  `waitForLaunchClearance` asks for room, then checks the pause through the new `waitWhileCoveredReporting`, and repeats while a pause held the launch.
  `waitWhileCovered` keeps its signature and delegates.
  The `start` doc line and the inline comment say every fresh attempt waits.
  No test was added or changed for the retry, resume-fallback or pause paths: the existing fixtures drive neither with the room engine.
  Those paths are not red-checked.
- Gate repair: the doc comment of `waitForLaunchClearance` is rewritten one sentence per line, so no line wraps mid-sentence.
- F5 (`docs: fix F5`): `docs/reference/claude-accounts.md` names the launch wait lines in the account block and the launch waits in the ledger sentence.

## Self-check

- fix-code-correctness, LOW: `held` is set by the unreadable-record notice too, an extra idempotent ask. Deferred: telling it apart needs `pauserecord.WaitUncovered` to report whether it held, a change to that package's API the parent may take or accept.
- fix-code-correctness, LOW: no test for the new retry, resume-fallback and pause branches. Deferred: the room engine fixture has no died-before-input script or pause geometry; no corruption case, per the rubric.
- fix-consistency: no findings.
- fix-affected-set, LOW: the guard exempts only `RoleAgent`, not orch sessions. Disputed, premise false: `internal/orchcli/cli.go:258` builds the orch's engine from `hubgeom.EngineWorktree(location)`, and `internal/hubgeom/engineworktree.go` returns task only for a worktree that is neither prime nor beam, where no orch runs.
- fix-proposal, LOW: a pause beginning during the re-ask went unchecked. Fixed with the loop above.
- fix-proposal, LOW: same as the first code-correctness finding; same disposition.
- fix-proposal, LOW (unverified): a retry's long wait exposes attempt 1's directory to another process's sweep. Disputed, premise false: `sweepOrphans` removes any run directory whose strand is gone and older than `minAge` (internal/shuttleengine/rundir.go:423,438), so a failed attempt's directory was never kept past that age, wait or no wait.

All four forks returned a report.

## Disputed

- fix-affected-set LOW (orch not exempt): premise false, evidence `internal/orchcli/cli.go:258`, `internal/hubgeom/engineworktree.go:64-82`.
- fix-proposal LOW (sweep of a failed attempt's directory): premise false, evidence `internal/shuttleengine/rundir.go:423`, `internal/shuttleengine/rundir.go:438`.

## Deferred

- F4: see the reason above; the parent decides on the reservation-id plumbing.
- F7: see the reason above; the parent decides whether to build a stop path into `Runner.start` or accept the gap.
- Fork LOW findings: the unreadable-record `held` and the missing branch tests, with the reasons under Self-check.

## Rulings

None reached me.
