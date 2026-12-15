## Goal

```markdown
Imported from [issue #464](https://github.com/Knatte18/loomyard/issues/464).

## What happened

The hub's orch thresholds were raised with `lym config orch` from 120000/160000 (soft/hard) to 200000/250000.
The running watcher went on asking for cycles as if the old values still held.
`lym orch status` showed the new values throughout, so the config looked applied.

## Evidence

Times are local, 2026-12-15. The config commit is from 13:22:07.
The watcher process was started on 2026-12-11; its current trace log began on 2026-12-14 09:50, when the binary was replaced.
The token count is the last usage in the session transcript before each request (input, cache read, cache creation and output).

| Request | Tokens | Trigger | Expected at 200000/250000 |
|---|---|---|---|
| 13:21:19, before the change | 141580 | soft (the mail offered a defer) | - |
| 13:27:07 | 185712 | hard | none |
| 13:43:04 | 261536 | hard | hard |
| 14:02:34 | 319660 | not logged | hard |
| 14:25:26 | 194841 | not logged | none |
| 14:54:56 | 181428 | hard | none |
| 15:06:13 | 195274 | hard | none |

Every request fits 120000/160000.
At the last one `lym orch status` printed `context_tokens` 194271, `threshold_tokens` 250000 and `cycle_trigger` `hard` together.

## Likely cause

Inferred from the behaviour, not read in the source: the watcher reads the thresholds when it starts and never again,
while `lym orch status` reads them from the config file.

## Suggested fix

- The watcher reads its config again on each tick, or when the file changes.
- `lym orch status` prints the thresholds the watcher is using, so a difference shows.
- Until then, `lym config orch` says that a running watcher needs a restart.

## Related

A `defer` reply to a hard request is ignored, which the trace logs as "defer ignored, only a soft cycle may be declined".
`lym creel post --reply <id> defer` still answers `ok: true`, so the orch believes the cycle is deferred until it times out.
The answer could say that the defer was refused.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - refused-defer-silent-to-orch (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-29c9a9 -->
- Ruled by arbiter on 2026-12-15, on finding F2, at round 1 at Code-Bouncer of run orch-watcher-stale-thresholds: Accepted gap: this run leaves the dropped \`defer\` reply to a hard cycle as it is, since the released board task T14 \`orch-refused-defer-silent\`, which depends on this task, already carries telling the orch that its defer was refused.
<!-- /lym:ruling arbiter-r1-29c9a9 -->
