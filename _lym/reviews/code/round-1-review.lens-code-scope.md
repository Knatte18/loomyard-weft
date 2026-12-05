```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: tracing each change in the diff to the board entry's goal points.

**Decisions.** The record has no `Added after Discussion` entries. The goal points under `## Goal` are:
- **G1:** the orch strands (`orch` and the numbered orch roles) set and lift `parked` on the operator's word.
- **G2:** the refusal stays for every other session: run agents, triage, intake and dobby.
- **G3:** the full-autonomy release pass still skips a parked entry, so a park the orch sets holds against its own later releases.
- **G4:** the orch's texts and the board skills say the orch parks and lifts only on the operator's word.

**Per change:**
- **C1** `internal/boardengine/park.go` `checkParkChanges` now passes through `isOperatorOrOrchSession`. It traces to G1 and G2. The beam orch `ly:&lt;slug&gt;:orch` carries role `orch`, so it falls under G1's "orch strands".
- **C2** `internal/boardengine/park.go` `parkChangeRefusal` text and the release refusal's way forward in `checkParkedReleases`. Forced by C1: the old text "only the operator parks" and "the operator lifts it" became stale.
- **C3** `internal/boardengine/park.go` file header and `internal/boardengine/doc.go` park paragraph. Forced by C1, as stale docs. They also restate G3.
- **C4** `internal/boardcli/doc.go` `parked` line. Forced by C1, as a stale doc.
- **C5** `contracts/orchrole/orch-role.md` new bullet. Traces to G4. Two parts go beyond it:
  - "its reason naming the operator and the date" traces to no goal point.
  - "on a run-held entry too" restates the existing rule that a park is no scope change, so the bullet stays consistent.
- **C6** `contracts/orchrole/role-autonomy.md` skip line. Traces to G4.
- **C7** `plugins/ly/skills/board/SKILL.md` parked line. Traces to G4.
- **C8** `internal/boardengine/park_test.go` `TestParkGuards` rows. Forced by C1, as tests of G1 and G2. The pre-existing row "the orch releases a parked task" stays and pins G3.

**Per decision:**
- **G1:** C1, with C8 as its tests.
- **G2:** C1, with C8's run-agent rows as tests. No row covers triage, intake or dobby, but they go through the same `agentname` role check, so this is no scope gap.
- **G3:** no code change is needed. The existing `checkParkedReleases` holds it, with the C3 doc text and the C8 row.
- **G4:** C5, C6 and C7.

**Findings**

1. LOW, `scope`, `contracts/orchrole/orch-role.md:449-450`. The new orch rule requires the park's reason to name the operator and the date. No goal point asks for that convention, and no traced change forces it. Evidence: `_lym/discussion/decision-record.md:13-16` (Idea) against `contracts/orchrole/orch-role.md:449-450`. Fix: drop "its reason naming the operator and the date", or keep it only if the parent rules it in scope.

Outside my lens: the `internal/boardengine/task.go:94` `Parked` field comment still says "only the operator sets or clears it". That is a stale text G4 implies, and it belongs to the affected-set lens.

Tool calls: none. I created no throwaway repositories.
