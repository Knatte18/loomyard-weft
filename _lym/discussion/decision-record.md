## Goal

```markdown
Makes each Code-Bouncer escalation settle on one decision by the right decider:
the closed-scope brief names the bug-entry exception, a hard-cap round under `full` goes to the operator,
a refused `--in-scope` records nothing, and a failed arbiter spawn is reported at once.

## Closed-scope review brief names the bug-entry decision exception

### Seen

In `burler-fixer-stencil-fixes` Code-Review round 1 (F1), a decision-class finding asking for a "No test seam" or "No bug fixed" record reached the parent through a brief saying `lym loom decision add` refuses once the scope is closed and that every call goes to a board note.
`lym loom decision add` still takes exactly those two bug entries after the scope closes.
The run accepted the gap, since its record limited it to stencil wording.

### Idea

- In the closed-scope branch of `answerRoute` (`internal/shedadapters/bouncerdecision.go`), add that a finding asking only for a bug entry's "No test seam" or "No bug fixed" record is still recorded with `lym loom decision add <slug> --by parent`; keep the board-note route for every other call.
- Correct the `scope_closed` comment in `contracts/recipes/jacquard-recipe.yaml` the same way.
- Add the test row the change needs.

## Hard-cap budget escalation asks the orch to accept, but accept is refused under full autonomy

### Seen

On 2026-11-30 `fabric-core-pull-replay` stopped at Code-Bouncer round 2, past the perch's hard cap, with cause `budget` and BLOCKING `fabric-test-code-net-growth` open.
The run watch line and the halt notice route it to the orch (`settle: orch`) and say the round "can only be accepted".
`lym loom circling accept` then refuses, because `beam.autonomy` is `full`, and `continue` is refused past the hard cap.
The orch has no verb that settles the halt, so it can only hold the run for the operator, and the chase would later post it as severe.

### Idea

The settlement table classes a hard-cap round with an open BLOCKING finding under `full` as `settle: operator`, so it reaches the operator at once as a severe halt.
The notice names the operator's ways forward (lower the worktree autonomy once and accept, or raise the hard cap and continue), never an accept the orch cannot run.

## Orch and arbiter both decide the same review escalation

### Seen

On 2026-11-30, the orch ran `lym loom circling continue plan-ahead-plan-inputs --in-scope F1` at a Code-Bouncer `decision` escalation, round 1.
The verb exited 1: F1 was a BLOCKING finding, not decision-class, and the round's only decision-class finding was F4.
A plain `continue` right after was refused with "a decision is already recorded for the escalated round".
`_lym/reviews/code/round-1-circling-decision.md` held `decision: continue` with `in_scope: [F4]`, committed at 13:31:08.
The orch had ruled F4 out of scope and filed it as a note, yet the round-2 reviewer and fixer took F4 as "ruled in scope by the parent".
The orch then had to message the fixer to drop F4.
What recorded F4 is not established: the refused verb itself, or the arbiter, which at the same kind of stop on `p0-is-the-hub-beam-value` the same day tried its own `circling continue` while the orch settled the round.

A third case the same day: `full-autonomy-dobby-check` at a Discussion-Bouncer `budget` escalation, round 2. The run watch line told the orch to decide; by the time the orch ran `circling continue`, a `continue` was already recorded and the run resumed (13:57:11), with no arbiter line to the orch first.

### Idea

A refused `--in-scope` writes no circling decision.
No step puts a finding in scope that the caller did not name.

## Arbiter never spawned for two review escalations after a deploy

Imported from [issue #319](https://github.com/Knatte18/loomyard/issues/319).

On Neve, two Code-Bouncer decision escalations got an arbiter attempt directory holding only `attempt.json`, with `"strand_guid": ""`, and no `prompt.md`, envelope or verdict:

- hub-wide-max-runs, attempt-2, spawned_at 2026-11-30T09:59:41+01:00, deadline 10:29:41; still empty at 10:23.
- landing-batch-gather-window, attempt-1, spawned_at 10:19:31+01:00; empty.

Arbiters spawned before 09:57 local (when the `bc7ba275d` autonomy rename landed and deployed) worked, and one spawned at 10:23 for burler-fixer-stencil-fixes did run.
Around the same time LOOM's notices were stamped `autonomy: false` while DOBBY's read `full` for the same runs, which suggests a long-lived process on the pre-rename binary refusing `full`.
Not traced, and it may not recur.

The runs sat halted at Code-Bouncer with nothing showing the arbiter had not started; the operator noticed them stuck, and the orch settled both by hand.
Expected: an arbiter that fails to spawn is reported to the parent at once, not left to its deadline.
This section covers only that report; chasing an arbiter left without a driver is not part of it.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-01): Sections 3 and 4 narrowed to what main lacks

Decision: Section 3 (a refused --in-scope writes no circling decision) gets no code change; the change description names the tests that already pin it, TestRecordInScopeContinue among them. Section 4 (arbiter spawn failure): the driver's hand-back after an arbiter call error adds a line telling the parent the arbiter did not judge the stop and why, sent with the relayed escalation notice; nothing else of section 4 changes.

Rationale: 41f21291a already makes a refused --in-scope write nothing, and 782ee4c57 already hands back at once on an arbiter start failure; the one gap left is that the parent's notice never says the arbiter failed to start. The arbiter-racing-the-orch path behind F4 is outside the entry's Idea.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - amendment-cap-raise-way-forward-loops (class design, severity MEDIUM, open in rounds 1)
  - awaits-operator-branches-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
