## Goal

```markdown
The study `docs/research/stall-watch-holes.md` found runs that stood stalled with no one acting on them.
This task fixes three of its causes in the dobby's stall watch, `internal/dobbyengine`.

## Cause 3: the chase of a halted batten run names no batten verb

`tenting-na-without-landlock` stood 808 awake minutes from 2026-12-15 06:50 UTC, with its work landed at 07:08.
Its child and its batten run had both stopped.
The orch resumed the child, then read the chase of the batten stop as one it had already settled.

`chaseLine` in `internal/dobbyengine/knockoff.go` picks `lym batten run` and `lym batten goto` as a batten stop's way forward,
but uses that text only for an arbiter or an unsettled halt.
A halt handed to the orch gets "settle the halt", and, after a recorded decision, `lym loom resume` in the task worktree,
which resumes the child and not the batten run.

- The chase of a halted batten run names the batten run as what stands, and its batten verbs.
- The decision tail names the verb that fits the stop.
- The knock-off post says the same.

## Cause 2: a pause lym sets itself holds the stall watch off without end

The push check paused `autonomy-executors` on 2026-12-06 at 19:13 UTC.
Its writer stood 66 minutes, worked on under the pause once the operator typed into its pane, and stood 166 minutes more.
The watch recorded nothing.

`tendercli.PausePair`, which the pre-push check in `internal/loomcli/prepush.go` calls, writes a plain pause with no reason.
Any pause that covers a run holds every stall and notice of it (`knockoff.go`, `runnotice.go`),
whether someone chose it or lym set it.
The run notices also skip a run whose batten status is not running, so its child goes unread.

- A pause lym sets itself carries its reason.
- Such a pause is a stall the watch chases once it stands past the watch's idle bound.
- A hold the orch or the operator chose stays quiet.
- The run notices read the child of a run whose batten status is not running.

## Cause 4: a standing stall is told once and then never again

`ts-loomcli-queue-flows` stood 57 minutes after its chase,
`gate-target-list-read-cost` 50 and `peer-link-core` 21 minutes after their posts,
and `tenting-na-without-landlock` 787 minutes after its knock-off.

A stall gets one chase and at most one post, and an idle or row-overrun stall no post (`chaseStall`).
A chased stall covers every later one at the same row visit (`coverStall`), and the nudge is one per visit.
An open post is repeated only while the operator's presence says Slack (`remindOfWaits`).

- A stall that still stands one chase interval after its chase is chased to the orch again, and again after each further interval.
- Where the knock-off row gives lym the step, a stall that stands after its second chase goes on as a knock-off, idle and row-overrun stalls included.
- The orch can answer a chase with a wait until a stated time, which keeps the stall quiet until then.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - chase-stencils-know-no-repeat-or-wait (class scope, severity MEDIUM, open in rounds 1)
  - gate-stall-key-pipe-unquoted-in-wait-command (class design, severity MEDIUM, open in rounds 1)
  - loosened-chase-count-tests-hide-repeats (class consistency, severity MEDIUM, open in rounds 1)
  - lym-pause-stall-keeps-heldat-after-other-pause (class design, severity MEDIUM, open in rounds 1)
  - paused-batten-run-child-unread (class scope, severity MEDIUM, open in rounds 1)
  - plain-pause-leaves-lym-reason-on-live-entry (class design, severity MEDIUM, open in rounds 1)
  - template-halt-chase-min-text-stale (class consistency, severity MEDIUM, open in rounds 1)
  - wait-silences-other-stalls-at-same-place (class design, severity MEDIUM, open in rounds 1)
  - wake-hold-pause-carries-no-lym-reason (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
