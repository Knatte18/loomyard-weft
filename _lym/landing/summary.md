# Route Code-Bouncer escalations to the decider that can settle them

A review escalation could reach a decider whose only offered verb was refused or wrongly described.
This change fixes three of those routes.

## What changes

- **Bug-entry exception in the closed-scope decision brief.**
  Once the scope closes at Code-Review, `lym loom decision add` still takes a bug entry's `No test seam` or `No bug fixed` entry.
  The closed-scope decision brief (`answerRoute` in `internal/shedadapters/bouncerdecision.go`) said the verb refuses outright and sent every call to a board note.
  It now records a finding that asks only for one of those two entries with `lym loom decision add <slug> --by parent`.
  Every other call keeps the board-note route, at the hard cap included.
  The `scope_closed` comments in the jacquard, darn and sampler recipes say the same.
- **Hard-cap round under full autonomy goes to the operator.**
  At or past a perch's hard cap no continue runs.
  Under `beam.autonomy` `full`, `lym loom circling accept` refuses a round holding an open BLOCKING finding, a red live gate or an unread input.
  Such an escalation was still stamped `settle: orch` and told the orch the round "can only be accepted", a verb the orch cannot run.
  - The Bouncer now marks it in the escalation record as `awaits_operator: true`.
  - The Bouncer's Reason, parent notice and brief name the operator's two ways forward:
    set `beam.autonomy` below `full` for that one accept, or raise the perch's hard cap and continue.
  - At full autonomy the shed driver reads the mark through the new `ArbiterSeam.AwaitsOperator`, skips the arbiter and relays the notice.
    It hands back under `stopclass.ClassOperatorStep`, which the settlement table answers `settle: operator`.
  - Below `full` the escalation keeps its cause's class and goes to the arbiter as before.
- **A failed arbiter call is reported at once.**
  When the arbiter call fails at a stop, a failed spawn among the causes, the hand-back now asks the parent to decide the stop.
  That question names why the arbiter did not judge the stop and is sent beside any relayed escalation notice.
  Before, the reason appeared only in the stop report's rules.

## Design decisions

- **A refused `--in-scope` already writes no circling decision.**
  `RecordInScopeContinue` checks the escalation's cause and every named id before it creates the decision file.
  `TestRecordInScopeContinue` in `internal/shedadapters/circling_test.go` pins that its refusals write nothing,
  and the `in-scope ruling` rows of `TestCirclingVerb_Refusals` in `internal/loomcli/circling_test.go` pin the verb's refusals.
  That section therefore takes no code change.
  The arbiter's own `continue --in-scope` racing another decider is left out of this change.
- **Arbiter spawn failures.**
  Rendering the arbiter's prompt before its attempt record is written, and the hand-over on a newer stencil board copy, already landed in `782ee4c57`.
  A start failure already handed back at once.
  This change adds only the line that tells the parent; nothing else of the arbiter call changes.
- **The Bouncer decides the operator-only mark, the driver acts on it.**
  The hard cap the Bouncer applies includes an amendment's clamped allowance, which no other reader sees.
  So the Bouncer records the mark when it writes the escalation, and the Reason it returns on a re-call reads the mark back.
  The driver also checks the run's level, so a level lowered after the escalation sends the round to the arbiter again.
- **The operator-step class** already means a halt with no settling action open and always reaches the operator at levels `true` and `full`.
  A restarted driver keeps a recorded operator-step class at an open stop, as it keeps an escalation class.
- **`awaits_operator` is written only when set**, so existing escalation records read unchanged.
  A binary without this change ignores the key.

## Tests

- `TestBouncer_DecisionEscalation`: the closed-scope brief names the bug-entry route, below and at the hard cap.
- `TestBouncer_AutoAccept` (the soft-cap table in `bouncer_escalation_test.go`): a new row puts a full-autonomy round with an open BLOCKING entry at the hard cap.
  It pins the `awaits_operator` mark, the operator's ways forward in the Reason and notice with no accept-only offer, and the same Reason on a re-call.
  The existing hard-cap row under `BlockingEscalates` alone pins that no mark is written there.
- `TestReadEscalationFacts`: the mark reads back as `AwaitsOperator`.
- `TestDecideDrive`: such an escalation relays and hands back instead of reaching the arbiter.
- `TestGoDriver_HandBackClassOfAStop`: at `full` it is handed back as `operator-step` with `settle: operator`.
  At `true` it keeps the budget-escalation class and `settle: orch`.
- `TestGoDriver_Settle`: an arbiter refusal at an awaiting stop sends two notices, the relayed one and the question naming the refusal.

## Merge danger

**Door:** two-way
**Blast radius:** loom
