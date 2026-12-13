## Goal

```markdown
## Seen

On 2026-12-13 at 13:40 the orch cycle pasted `/compact <focus>` into `ly:orch` while a background command's completion had just started a turn.
Claude Code queued the paste ("Queued · ctrl+x ctrl+s to send now") and ran it once that turn ended.
Shuttle saw a turn start after the paste and reported to creel that the command "reached the agent as a prompt and did not run".
creel then delivered the same compact again, so the session got a second `/compact` straight after the first had finished.
The operator interrupted the second; it would only have cost a full compact for nothing.

The creel daemon log of the Bolt holds the failure line, receiver `ly:orch`, trace `04146304fe253445`.

## Idea

A slash command Claude Code shows as queued has not failed: it runs when the turn ends.
Shuttle's check after the paste should tell a queued command apart from one taken as a prompt,
and on a queued one wait for it to run, read through `CompactedSince` for a compact, instead of failing the delivery.
A resend of a session command should first check whether the earlier one took effect,
so a compact, clear or skill load is never run twice.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity LOW, open in rounds 2)
  - F2 (class decision, severity LOW, open in rounds 2)
  - F3 (class decision, severity LOW, open in rounds 2)
  - F4 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-c3c9ea -->
- Ruled by arbiter on 2026-12-13, on finding F2, at round 1 at Code-Bouncer of run queued-compact-resent: Accept: a command seen queued confirms with nil instead of waiting for it to run. This meets the goal, since the delivery no longer fails and creel does not resend. A wait would need a bound no record sets, because the turn it waits behind can outlast any submit window. A compact still returns early on its compact session start inside the window. The pending-send retry check backs up the case where the queued reading misses. The change description states why CompactedSince is not used.
<!-- /lym:ruling arbiter-r1-c3c9ea -->

<!-- lym:ruling arbiter-r1-adf42d -->
- Ruled by arbiter on 2026-12-13, on finding F3, at round 1 at Code-Bouncer of run queued-compact-resent: Accept the gap: it needs the queued reading to miss first. That reading is now tied to the command's own message line. The hold the finding proposes would add a new bound setting that no record names.
<!-- /lym:ruling arbiter-r1-adf42d -->

<!-- lym:ruling arbiter-r1-740799 -->
- Ruled by arbiter on 2026-12-13, on finding F7, at round 1 at Code-Bouncer of run queued-compact-resent: Accept: if a session of the landing source restarts past the record's offset, that session was cleared or compacted anyway, so the retry typing nothing still leaves the effect the command asked for. The next send to the strand clears the record, and no signal the code reads ties a session start to the paste that caused it.
<!-- /lym:ruling arbiter-r1-740799 -->

<!-- lym:ruling arbiter-r1-e217a5 -->
- Ruled by arbiter on 2026-12-13, on finding F8, at round 1 at Code-Bouncer of run queued-compact-resent: Accept the gap the change description states. The goal names compact, clear and skill load. Reload-plugins and remote-control write no session start, and they keep their former retry, which now applies only when the queued reading misses.
<!-- /lym:ruling arbiter-r1-e217a5 -->

<!-- lym:ruling arbiter-r2-e8a8e8 -->
- Ruled by arbiter on 2026-12-13, on finding F1, at round 2 at Code-Bouncer of run queued-compact-resent: Accept, as ruling arbiter-r1-c3c9ea does: a command seen queued confirms with nil at window close, because the turn it waits behind can outlast any submit window. A compact still returns early on its own session start inside the window, and the pending-send retry check covers the case where the queued reading misses.
<!-- /lym:ruling arbiter-r2-e8a8e8 -->

<!-- lym:ruling arbiter-r2-e73f3d -->
- Ruled by arbiter on 2026-12-13, on finding F2, at round 2 at Code-Bouncer of run queued-compact-resent: Accept the gap, as ruling arbiter-r1-adf42d does: it needs the queued reading, which is now tied to the command's own message line, to miss first. The proposed hold would need a new bound that no record names.
<!-- /lym:ruling arbiter-r2-e73f3d -->

<!-- lym:ruling arbiter-r2-2a7820 -->
- Ruled by arbiter on 2026-12-13, on finding F3, at round 2 at Code-Bouncer of run queued-compact-resent: Accept, as ruling arbiter-r1-740799 does: when a session of the landing source restarts past the offset, the session was cleared or compacted anyway, the next send clears the record, and no signal the code reads ties a session start to the paste that caused it.
<!-- /lym:ruling arbiter-r2-2a7820 -->

<!-- lym:ruling arbiter-r2-afecc7 -->
- Ruled by arbiter on 2026-12-13, on finding F4, at round 2 at Code-Bouncer of run queued-compact-resent: Accept the gap, as ruling arbiter-r1-e217a5 does: the goal names compact, clear and skill load. Reload-plugins and remote-control write no session start and keep their former retry, which now applies only when the queued reading misses.
<!-- /lym:ruling arbiter-r2-afecc7 -->
