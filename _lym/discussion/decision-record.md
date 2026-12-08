## Goal

```markdown
## What was seen (Neve, 2026-12-08)

A 10 s `top` sample on Neve, with three to four runs in flight:
the prime's `lym beam dobby` used 44 % of one core, and had used 11 h 25 min of CPU in 73 h since it started (about 15 % of a core on average).
For comparison, `lym batten overview` used about 4 % of a core on average (1 h 54 min in 45 h),
the hub's tmux server about 3 %, and every other `lym` process under 3 % each.

The dobby mostly waits, yet it polls: its loop (`internal/dobbyengine/loop.go`) ticks at batten's `notice_probe_s`,
and each tick lists runs from the prime's status files, reads children, stalls and watches, and judges each run anew.

## Idea (operator, 2026-12-08: the dobby should be event-driven)

- Profile the dobby while runs are in flight (a CPU profile or sampled stacks) to find what each tick costs.
- Make it event-driven: wake on a change to what it reads (inotify on the run status files and the board, creel mail, a pass exit),
  and keep a timer only for deadlines it must meet itself, such as a stall's chase time or the heartbeat.
- A tick with nothing changed does no work.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F11 (class decision, severity MEDIUM, open in rounds 2)
  - event-driven-loop-and-profile-not-built (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-98a71c -->
- Ruled by parent on 2026-12-08, on finding F2: The shared go-git object store is this task's answer: it removes the measured dominant cost (pack index decoding per fresh handle), and the loop already wakes on events; the orch measures the prime dobby's CPU after install, and only if it still costs much while waiting does an event-driven probe tick become its own task.
<!-- /lym:ruling parent-98a71c -->

<!-- lym:ruling arbiter-r2-4195df -->
- Ruled by arbiter on 2026-12-08, on finding F11, at round 2 at Code-Bouncer of run dobby-cpu-cost: Accept the gap. The shared go-git object store is this task's answer, as ruling parent-98a71c settles, and the code stays as it is. The event-driven loop and the CPU profile are not built in this task.
  Follow-up work outside the run, filed as the board note dobby-cpu-cost-followup-4195df (Measure the dobby's CPU after the shared go-git object store).
<!-- /lym:ruling arbiter-r2-4195df -->
