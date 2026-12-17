---
dispositions:
  - id: F15
    disposition: fixed-differently
    reason: "The fix proposed a new shedengine.TransientClass as the carrier. A transient class is by its contract one a re-step can clear (internal/shedengine/transient.go:10-14); the loop re-steps once every class LeavesToDriver does not claim (internal/shedverbs/loop.go:484-489); and callers read shedtransient.Class(err) != \"\" as a failure to retry or a session to keep (internal/landingshed/prsession.go:246, internal/loomshed/samplersession.go:511, internal/beamcli/pr.go:491). The carrier recorded instead is a new refusal kind, shedengine.RefusalOperatorApproval, marked in refusedStart. persistFailed already persists RefusalOf(callErr) into the status's refusal field (internal/shedengine/run.go:411). The record adds a Stop.Refusal field read from the status and from the step envelope, a classOf case and a decideDrive hand-back."
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
---

# Round 4 fixer report

## Changes

- F15 (fixed differently; see the frontmatter reason).
  - D3's first bullet now names the carrier, `shedengine.RefusalOperatorApproval`, set in `refusedStart` through `shedengine.MarkRefusal`; the socket probe's refusal and the prime refusal take no mark.
  - It names the path to the driver: `persistFailed` writes the status's `refusal`, and a new `Stop.Refusal` is read in `stopFromStatus` and from a `refusal` key in `stepErrFields`.
  - It adds the `classOf` case after the hand-over and `lymClassOf` cases, and a `decideDrive` hand-back ahead of the hand-over and tackler rules. It also says why the kind is no transient class.
  - The support log's `Unverified` line is replaced by a round-4 `Carrier` fact covering:
    - how the failed launch reaches the driver;
    - `DriverBounded` and the loop's re-step;
    - `classOf`'s order;
    - the import check `go list -deps ./internal/shedengine`.
  - The D3 criterion's `classOf` row now builds a `Stop` with the `Refusal` field set. A `checkStart` row in `internal/shuttleengine` pins the mark.
- F16.
  - D3's Slack bullet states today's `knockOffHaltLine` output and has an `operator-step` halt's knock-off carry the way forward from `ChildReading.Error` whole, followed by the note-close, lift and resume commands. The run relay reads the same error for the note.
  - The bullet also records that `lym tender pause --hold` writes the pause record entry and the batten pause intent, never batten's state or `pause_requested`. So `knockOffs` reaches `knockOffRun`, whose halt post sits outside the `pause.Covered` branch.
  - The facts are in the support log's `Hold and the post (round 4)` bullet, which resolves the review's unverified point. The D3 flow test now takes the hold already in place.
  - The stall-chain `Unverified` line and the no-nudge check are kept.
- F17.
  - D6 names `stopclass.OperatorReach` (new) for the channel.
  - At `full` the Slack post is now the keyless knock-off `[operator] knock-off <item slug>:` through `lym creel post` to `<shortname>:SLACK`, with the evidence on mentions and on `ParseKnockOffHeader`.
  - D11 states what the `Knock-offs` section gains.
  - The Review criterion now names the knock-off line and the verb.
  - The support log had no line saying `KnockOffPrefix` needs a run slug and stop key, so nothing was dropped there. The Slack fact now records the knock-off body, the mention rule and the orch's verb.
- F18.
  - D2's arbiter clause is replaced word for word with the added entry's text.
  - The D2, D3 criterion carries the entry's replacement phrase and names what Go can assert: the `RuleBudget` rows in `internal/arbiterstop/budget_test.go` and the budget-rule order in `TestPrompt` (`internal/shedarbiter/prompt_test.go`).
  - No test in `internal/arbiterstop`, `internal/shedarbiter` or `internal/loomcli` drives an arbiter verdict. `TestArbiterVerb_RecordsNotesAndRulings` and the circling tests drive verbs only.
  - The criterion keeps an assertion that fails on unchanged code: the deferred-round row at `full`.
- Gate repair: the gate refused the two citations of `shedengine.RefusalOperatorApproval` (D3's carrier bullet and the D3 criterion) as unresolved symbols;
  both are now marked ` (new)`, since the record adds the constant.
- No test was added or changed in this round, since the target is the decision record; nothing to red-check.

## Self-check

The self-check edits followed it:
- D3 notes the loop's single re-step, places the approve command after tenter's output, and names the note-close command in the post.
- D6 sends one knock-off per instruction, gives the mention rule with the earlier phrase, and records that a board-item knock-off is never reminded, so the user note is the lasting channel.
- D11 drops the orch role's keyed clause for module instructions and limits the reminder sentence to run knock-offs.
- The support log gets corrected `LeavesToDriver` wording and a round-4 entry.

| Lens | Severity | Finding | Disposition |
| --- | --- | --- | --- |
| fix-consistency | MEDIUM | D11 leaves the keyed module-relay clause of orch-role.md standing | fixed |
| fix-consistency | LOW | support log's review rounds stop at round 3 | fixed |
| fix-proposal | MEDIUM | a keyless knock-off of a board item gets no reminder or end event | fixed |
| fix-proposal | LOW | one knock-off per entry sends N phone notifications | fixed |
| fix-claims | LOW | `DriverBounded` is asked of the empty class too | fixed |
| fix-claims | LOW | `LeavesToDriver` re-steps nothing; the loop re-steps once | fixed |
| fix-claims | LOW | the approve command is not last in `refusedStart` | fixed |
| fix-claims | LOW | the mention rule also accepts the legacy phrase | fixed |
| fix-way-forward | LOW | the post's commands omit closing the user note | fixed |

Every fork returned a report. No fork named a throwaway repository.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
