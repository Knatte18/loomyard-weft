---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The flush lists only events whose new `delivery` field reads `batched`, not every event of its scope since the retention bound: the proposed rule alone re-lists every event that woke the orch, such as a landing posted at once while the worktree ran at `halts`, since the mark holds only ids the flush reported (self-check, fix-proposal lens)."
  - id: F5
    disposition: fixed-differently
    reason: "The fallback scope is a new `beam` field each event of the five classes records, not 'the worktree that recorded it': a hub event records the machine and the actor but no worktree (internal/hubevents/doc.go), so the proposed scope had no carrier."
  - id: F6
    disposition: fixed-differently
    reason: "The proposed `--in-scope <id>` at a `hard-cap` escalation is refused in code (internal/shedadapters/circling.go:119, ErrInScopeCause), so D4 also widens that check to a `hard-cap` escalation whose segment holds a grant, and the Constraint on `--in-scope` says so. The acceptance row moved off the driver-rule test, which runs neither the arbiter nor the circling verb, onto the D3 arbiter test and a new circling verb test (self-check)."
  - id: F7
    disposition: fixed-differently
    reason: "The digest counts by a `delivery` field on each event, the proposal's second option, not by flush events naming ids: counting by flush events counts a batched event flushed after the span ends, or whose flush post failed, as a wake (self-check, fix-proposal lens). The flush event still names the ids it reported."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Fixer report — discussion round 1

Every change is in `_lym/discussion/decision-record.md`.
F10 is decision-class and stays with the run's parent.
This round has no gate: the target is a decision record.

## Changes

- F1: D5 says the landing-halt kind is new. It is set at every halt `landingshed.HandsBack` admits today, one kind per cause, and is persisted beside the run's status, in the run state the driver builds its stop from. The self-check made the list follow the `HandsBack` rule: the owner halt is out (`OwnerHaltPrefix`, `finalize_owner.go:19`), and the fix review, turn, dirty-tree and pawl escalate halts are in. The Auto-mode line now reads "the halt kinds D5 introduces".
- F2, option (b): D5 says a re-run lands only when its gate reports no package over budget, and a package over budget on both runs is handed back. The rationale says why a budget-only halt under load is transient and how `landingshed`'s no-rerun rule changes at `full`. A Review bullet asks `internal/landingshed/doc.go`'s budget-only paragraph to state the one re-run.
- F3: a batched landing records its `landing`-class event first and clears the owed line only once that append has succeeded. A failed append posts the notice at once. The mark advances only after the flush's post goes out. The self-check added that the dobby's event seam returns the append's error, since `recordEvent` returns nothing today. The D1 acceptance bullet has a row for a flush post that fails once.
- F4 (fixed differently): the mark holds every id reported within `report.event_retention_days`. Each flush lists the `batched` events of its scope since the retention bound that the mark does not hold. The rationale cites `internal/hubevents/doc.go`. The acceptance bullet's late event is now another machine's line merged by replay.
- F5 (fixed differently): a triage-agent event is scoped to its dobby's worktree, and an event with no slug, or whose slug the board no longer holds, is scoped by a new `beam` field. Each D9 outcome event names the note's slug and, for a darn task, the task's slug. The D1 acceptance bullet includes a triage fold outcome.
- F6 (fixed differently): after the grant, the driver sends the stop to the arbiter. The arbiter reads the cause from the circling records, runs `circling continue` below the raised cap, and rules decision-class findings as D3 does. The in-scope check admits a granted `hard-cap` escalation.
- F7 (fixed differently): each event records `delivery`, and the digest counts by it. The D8 acceptance bullet counts a span with one landing that woke the orch at `halts` and one batched at `full`.
- F8: the dobby leaves `Decision for` notes out of the batch. The guard admits only a `darn` task made from batch notes, with no status, `run_settings`, `depends_on`, project, lane, order, front, priority or `discussed`, so the write releases it. The queue change the guard refuses is a move of tasks already queued. The agent's strand name carries no slug. The board acceptance bullet refuses a darn task carrying `run_settings`.
- F9: a ruling whose correctness rests on an outside action hands on, and it is the fourth item of the hand-on list. An outside action that does not affect the ruling is named in the note, and the segment closes.
- F11: the grant covers every review segment, Harden-Bouncer's included, and that segment's cap reader is in the list of cap readers.
- F12: the seating row reads "release order among tasks other than the triage agent's own darn tasks".
- F13: every test bullet names Tier 0. The dobbyengine triage, landing-notice, configengine, stopclass, shedarbiter, reportengine and boardengine tests all call `tiergate.Require(t, 0)`, apart from 13 tier-1 tests in other parts of those packages.

## Self-check

- fix-consistency, LOW, "three hand-on cases" was stale: fixed (now "four").
- fix-consistency, LOW, no arbiter criterion for the D4 ruling: fixed, together with the fix-way-forward MEDIUM below.
- fix-consistency, LOW, the tolerant-records constraint named only `class`: fixed (it now names `class`, `beam` and `delivery`).
- fix-consistency, LOW, the owner halt had two names: fixed, together with the fix-proposal MEDIUM on the halt list.
- fix-claims, MEDIUM, the dobby's event seam reports no append outcome: fixed.
- fix-proposal, MEDIUM, the mark re-lists events that woke the orch: fixed with a `delivery` field.
- fix-proposal, MEDIUM, the halt list wrongly included the owner halt and missed some `LandingStopPrefix` halts: fixed by naming the `HandsBack` rule.
- fix-proposal, LOW, the guard omitted status, `depends_on` and `discussed`: fixed.
- fix-proposal, LOW, the digest miscounted events at a span's edge: fixed by counting on `delivery`.
- fix-way-forward, MEDIUM, the driver-rule test could not reach the in-scope row: fixed (the row moved to the D3 arbiter test and a circling verb test).
- fix-way-forward, LOW, the guard's bound did not cover a release: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
