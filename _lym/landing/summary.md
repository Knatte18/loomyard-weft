# The orch sets and lifts an entry's park on the operator's word

The board refused every named session's change to an entry's `parked` field, so an orch strand could not park an entry or lift a park even when the operator asked for it in chat.
The operator then had to type the board write by hand, although the orch writes every other board field for them.

## What changes

- `checkParkChanges` in `internal/boardengine/park.go` now lets an orch thread through, as it lets the operator through.
  It uses the existing `isOperatorOrOrchSession`, so the plain orch (`ly:orch`), a numbered orch (`ly:orch-2`) and a beam's orch (`ly:<slug>:orch`) all pass.
  A run's agent, the triage and intake strands and every other named session are still refused, and the refusal now says that an orch may park on the operator's word.
- The release guard is unchanged: no write releases a task under a park, the orch's included.
  A park the orch sets therefore holds against the full-autonomy release pass.
  The release refusal's way forward now says to lift the park on the operator's word alone, since the orch may now be the one to lift it.
- The orch role text (`contracts/orchrole/orch-role.md`) says the orch writes a park, or its lift, into `parked` when the operator asks, on a run-held entry too, and never without the operator's word.
  `role-autonomy.md` and the `ly:board` skill say the same.
  The package docs of `boardengine` and `boardcli` follow.

## Tests

`TestParkGuards` in `internal/boardengine/park_test.go`:

- The rows where the orch parks an entry and lifts a park now pass, where they were refused before.
  New rows cover a numbered orch parking an entry and a beam's orch lifting a project's park.
- The refusal rows now use a run agent, which parks, lifts and removes a parked entry.
  The rows where a refused session edits, merges into or prunes a parked entry now also use a run agent.
- The row where the orch releases a parked task is still refused.

## Merge danger

**Door:** two-way
**Blast radius:** board
