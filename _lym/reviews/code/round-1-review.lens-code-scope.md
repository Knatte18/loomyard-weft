```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the board entry's Goal points and found no scope findings.

**Decisions** (the record has only a Goal, and no `Added after Discussion` entries):
- **G1.** A running beam project's body can be corrected, at least by the operator or by an orch on the operator's word.
- **G2.** The Goal offers two ways to do it as examples, not requirements: allow a body edit that leaves scope unchanged, or let `--record-file` (or a sibling verb) update the body and the record together.
- **G3.** Failing that, the refusal names the decision-record route itself.

**Changes → decisions**
- **C1.** `checkRunLocks` gains the `correctsBody` parameter, and `board.go:218` sets it from `isOperatorOrOrchSession(b.strandName)` (`runlock.go`, `board.go`). Traces to G1. It also follows G2's first example by who writes rather than by whether the edit changes scope; the summary explains why.
- **C2.** The `replayCorrectsBody` constant and the two replay call sites (`replay.go`). Forced by C1's signature change.
- **C3.** `bodyEditRecordWarning` gets a new branch for a held project body, with matching doc comments on `UpsertResult.RecordWarning` and `UpsertTaskReporting` (`decision.go`, `siblings.go`). Traces to G1: it tells the person correcting the body that the edit does not reach the record and names the scope route. That is a direct consequence of keeping the body and the record as separate stores, so it is not unrequested scope.
- **C4.** The `ProjectRecordLockedError` message now names the decision verb and who may correct the wording (`runlock.go`). Traces to G3; it also names the G1 route for the sessions the board still refuses.
- **C5.** `docs/overview.md`, the `boardengine/doc.go` hunk, and the `ProjectRecordHeld` and `checkRunLocks` doc comments. Forced by C1 and C4 (they would otherwise be stale).
- **C6.** Test changes in `runlock_test.go` (writer per row, new rows, message assertions, the `upsertBodyWarning` helper) and the `CheckRunLocks` calls with the new argument in `sketch_test.go` and `runlock_test.go:385`. Forced by C1, C3 and C4.

**Decisions → changes**
- **G1:** C1, C3, plus the forced C2, C5 and C6.
- **G2:** the scope-unchanged example is covered in substance by C1. The record-and-body-together example is not built; it is optional, and `_lym/landing/summary.md` "Design decisions" says why it was left out. No finding.
- **G3:** C4.

**Findings:** none.

Note for the handler:
- **Beam's-orch refusal.** The Goal's Seen section says the beam's orch was refused with the "takes no scope edits" message, which is `RunLockedError` (`runlock.go:104`, applied when `RunHolds` is true). At `running · Beam-Await` a beam project is in `holdFreeProducers` (`runlock.go:57`), so that path does not fire for it, and the diff leaves it unchanged. I could not reconstruct why the beam's orch hit it. G1's "at least by the operator or by an orch" is met through the operator's and the prime orch's paths in any case.
- **Out of my lens.** `contracts/orchrole/role-beams.md:214` still says the board refuses any edit of the project's body. That belongs to code-affected-set.

Tool calls:
1. `git grep` for a "claimed" refusal in `boardengine` and `boardcli`, to check whether a refusal separate from the run lock answers G1's beam's-orch case. My context did not show one, and the search found none.

Throwaway repositories created: none.
