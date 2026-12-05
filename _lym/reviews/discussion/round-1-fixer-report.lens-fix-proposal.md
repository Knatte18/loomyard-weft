```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I tested the reviewer's proposals that the fixer applied as written (F1, F2 option b, F3, F4, F5, F7, F8, F9, F11, F12, F13) against concrete cases.

**MEDIUM: D1's new mark rule (F4) re-reports events that already woke the orch.**
Changed text: "The flush's mark holds every event id it reported within `report.event_retention_days`. Each flush lists every event of its scope since the retention bound whose id the mark does not hold."
- The case: a worktree runs at `halts` for days, so each landing posts a notice at once and records a `landing`-class event. It is then set to `full`, and its dobby starts and later restarts with the mark on disk.
- The next flush reads from the retention bound. Every one of those landing events is missing from the mark, because the flush never reported it, so the flush lists them all again.
- The same happens to a `lym-settle` or `landing` event recorded while `beam.orch_wake_batched` left that class out, and to the notice that F3's fallback posts at once.
- The cause is that the `class` field records an event's class, not how it was delivered. The record says this itself: the F7 premise accepted into D8, "An event of the span counts as batched when a flush event names its id, and as a wake otherwise".
- The old rule (mark less one interval) never reached that far back.
- The fix needs a lower bound that a restart keeps, such as the mark's first-flush time, or a delivery mark on each event as F7 offered.

**MEDIUM: D5's list of halt sites (F1) puts in one halt that is not a landing halt and leaves out several that are.**
Changed text: "`landingshed` gains a typed landing-halt kind, which it sets at each landing halt site: … a lock record that does not name the run, and an owner halt."
- "An owner halt" halts behind `OwnerHaltPrefix = "owner check: "` (`internal/landingshed/finalize_owner.go:19`). It is not `LandingStopPrefix = "landing stop: "` (`internal/landingshed/fixerrun.go:29`), so `HandsBack` does not count it as a landing hand-back today. Yet D5 hands it back "as today" through the landing hand-back rule.
- The list leaves out halts that do carry `LandingStopPrefix`:
  - a fix review out of rounds, a turn without a usable result, and a tree left dirty (`internal/landingshed/doc.go:168-169`);
  - the rerun of a gate whose config did not load and that refuses again (`doc.go:147-149`);
  - a pawl run's escalate halt (`doc.go:185`).
- A writer who follows the list leaves those halts without a kind. D5 says the driver reads only the kind, "never the reason text", so it no longer recognises them as hand-backs.
- The fix is to name the sites by rule: every halt `HandsBack` admits today, owner halts excluded.

**LOW: D9's guard bound (F8) still lets through fields the intake guard refuses.**
Changed text: "with no `run_settings`, project, lane, order, front or priority".
- The intake guard also refuses `status`, `depends_on` and `discussed` (`internal/boardengine/intakeguard.go:129-131`).
- As written, a darn task the agent makes with `depends_on` or `discussed` set passes D9's guard.

**LOW: D8's new counting rule (F7) counts batched events as wakes at the edge of a span.**
Changed text: "An event of the span counts as batched when a flush event names its id, and as a wake otherwise".
- A batched event stamped near the end of the span is flushed after the span ends.
- A batched event whose flush post failed (F3 retries it) has no flush event yet.
- Both count as wakes. The rule should name its bound: a flush event up to one interval after the span counts, or the digest reads flushes past the span's end.

No finding on F2, F3, F5, F9, F11, F12 or F13. Harden-Review is a segment like the others (`internal/loomcli/hardenwiring.go:388`), so the grant covering it under F11 holds.

No throwaway repositories created.

Tool calls:
- grep of the prefix constants in `internal/landingshed` and of harden references in `internal/arbiterstop` and `internal/shedarbiter`: my context lacked the prefix values behind the owner halt.
- grep of `internal/loomcli/hardenwiring.go` for segment and escalation wiring: my context showed only `hardenHardCap`, not how the segment is registered.
