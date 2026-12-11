---
dispositions:
  - id: F6
    disposition: fixed-differently
    reason: "The proposal's pause clause, not while a pause record covers the run, was scoped to stall posts only: holdKnockOffs drops only posts keyed to a stall (internal/dobbyengine/knockoff.go:457-461), and openPosts keeps a settle: operator halt's post while the run stands at that halt (knockoff.go:399, :482), so that halt is still reminded of while paused. The proposal's unverified fact was resolved: a halt stamped settle: orch becomes a halt stall (knockoff.go:522-528), and an unstamped halt an unsettled-halt stall while no driver or arbiter is live (internal/dobbyengine/stopstall.go:102-117); at full the dobby posts and reminds of either once its chase has stood (knockoff.go:659-670), so D4 names them among the reminded knock-offs."
---

# Round 3 fixer report — discussion

## Changes

- **F6** (fixed differently), `_lym/discussion/decision-record.md`:
  - D4: replaced the sentence that the dobby reminds of every open knock-off with two reminded kinds.
    The first is a knock-off post the dobby made itself: a `settle: operator` halt, or at `full` a stall that is not slowness alone.
    Such a stall includes a `settle: orch` halt and an unstamped halt no live driver or arbiter settles.
    A stall's post gets no reminder while a pause record covers the run, but a `settle: operator` halt's post keeps its reminders.
    The second is a wait at PR-Review or Sampler-Session.
    D4 now also states that a `held`, `split ready` or `merge ready` line, and a knock-off the orch relays, get no knock-off reminder.
    A halt the orch relays is reminded of only through the dobby's own stall post.
  - D4 Rationale: narrowed the claim that the reminder exists to the knock-offs and waits the dobby reminds of.
  - D6, `scanThreads` bullet: split the older-knock-off answer path in two.
    A reminded knock-off or wait is answered under its latest reminder line or top-level.
    Any other knock-off is answered only top-level past `threadRetention`, and a thread reply under it is not read.
  - Unverified fact in the `fix`: resolved by reading `readRunStall` (`knockoff.go:494-528`), `readStopStall` (`stopstall.go:95-120`) and `chaseStall` (`knockoff.go:623-682`).

## Self-check

- fix-claims, MEDIUM: the pause sentence covered the `settle: operator` halt post, which `openPosts` keeps open while paused. Fixed as proposed: the sentence now covers only a stall's post, and a sentence states the halt post keeps its reminders.
- fix-proposal, MEDIUM: same defect as the fix-claims MEDIUM, merged with it. Fixed as proposed by the same edit.
- fix-claims, LOW: an unstamped halt makes a stall only while no driver or arbiter is live to settle it (`stopstall.go:106-109`). Fixed as proposed: D4 states that condition and cites `stopstall.go:102-117`.
- fix-consistency, LOW: the Auto-mode assumption on D6 framed the reminder-line read as covering every open knock-off. Fixed as proposed: it now states that a knock-off the dobby does not remind of is answered past 24 hours only top-level.
- fix-consistency, LOW: the full autonomy line in D12 and the Scope bullet say "its reminders". Disputed, premise false: the lens itself notes that both lines name what may reach Slack and do not promise a reminder for every knock-off, so they do not contradict D4.
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
