```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to the goal points of the board entry.

**Decisions.** This is a decision record alone, so the goal points come from the board entry's `## Goal`. The record has no `Added after Discussion` entries.
- **G1:** do not end `pushed` when the new remote tip is the task head, or an ancestor of it, as read after the session. The alternative offered is to hold the pusher off the branch.
- **G2:** keep the stop for a remote tip that holds commits the task worktree lacks, and for a deleted ref.
- **G3:** settle which of the two push rules the fixer follows.

The `## Idea` paragraph's intent, that the fixer's own commits pass and only a move holding commits the session did not make stops the run, is carried by G1 and G2.

**Per change:**
- **C1** (`internal/landingshed/fixerrun.go` `run`, lines 183–205): moves the `TaskHead` read after the session and tests `IsAncestor(remoteAfter, taskHead)`. Traces to G1. Its non-held branch keeps the pushed end for a deleted ref (`remoteAfter == ""` leaves `held` false) and for a tip the head lacks, so it also builds G2.
- **C2** (`fixerrun.go`): the `fixerOutcome.startHead` → `taskHead` rename, the `fixerEndPushed` comment, the `run` doc comment, the error and log text, and the `haltReason` cause and way forward. All forced by C1.
- **C3** (`internal/landingshed/doc.go` lines 79–81): the package comment states the new rule. Forced by C1, since it made the old sentence stale.
- **C4** (`internal/landingshed/fixerrun_test.go`): the changed pushed row, the new own-commit row, the retargeted start-head row and the changed error-text assertion. Forced by C1.
- **C5** (`contracts/stencils/landing/landing-template-fixer.md` line 46): "Never push, whatever the editing passage above permits". Traces to G3: it settles the rule in favour of never-push.

**Per decision:**
- **G1:** C1, with C2, C3 and C4 following from it.
- **G2:** C1, through the non-held branch and the deleted-ref path, which the deleted-ref and pushed rows in C4 pin.
- **G3:** C5.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point has a change that builds it. Neither the pusher hold nor anything outside G1 to G3 was added. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none. Every file I needed was already in the inherited context.
