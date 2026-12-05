---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/task.go:94
    summary: Two Go comments still say only the operator changes a park, though the guard now lets an orch strand through.
    fix: "In internal/boardengine/task.go, replace the Parked field comment's line `// only the operator sets or clears it.` with `// the operator sets or clears it, or an orch on the operator's word.`. In internal/boardengine/store.go, on the UpsertPayloadKeys doc comment line about \"parked\" (around line 594), replace `the write critical section refuses an agent session's change to it.` with `the write critical section refuses its change from any session but the operator's or an orch's.`."
---

### [MEDIUM] Stale comments still say only the operator changes a park

**Location:** `internal/boardengine/task.go:94`, and `internal/boardengine/store.go:594`.
**Issue:** The `Parked` field comment says "only the operator sets or clears it".
The `UpsertPayloadKeys` doc says the write critical section "refuses an agent session's change to it", and an orch strand is an agent session.
After the change in `internal/boardengine/park.go:58`, `checkParkChanges` passes the operator and every orch strand through `isOperatorOrOrchSession`.
So both comments now misstate who may park.
The focus directive names the `Parked` comment.
`internal/boardcli/cli.go`'s upsert help says nothing about who parks, so it needs no change.

## Rejected

- code-scope's LOW scope finding on `contracts/orchrole/orch-role.md:449-450` ("its reason naming the operator and the date"): this is how the bullet carries out the goal's "on the operator's word". `Parked` is documented as the operator's reason, so naming the operator in it keeps the record checkable. It is part of the licensed text, not added scope.
- Handler check: `internal/boardcli/doc.go` says the orch strand may pass `parked` without adding "on the operator's word". That package doc states what the guard accepts, which is accurate. The goal asks for the orch's texts and the board skill to state the operator's-word rule, and `orch-role.md`, `role-autonomy.md` and `SKILL.md` all do.
- Handler check: the release refusal's new way forward ("on the operator's word alone, lift it with …") still names a way forward, as `PATTERN-refusal-way-forward` asks, and `TestParkGuards` asserts only its substrings, which still hold.

Focus verdicts: the guard passes `ly:orch`, `ly:orch-2` and `ly:area:orch`, and refuses run-agent, triage, intake and dobby names.
`checkParkedReleases` takes no strand name, so a release under a park stays refused for the orch, and the row "the orch releases a parked task" pins it.
The renamed `TestParkGuards` rows keep their refusal texts and expected parks, and the added rows are rows in the one table test, not duplicates.
The `Root-Cause:` trailer names the empty-strand-only gate in `checkParkChanges`, which is the line the diff changes.
