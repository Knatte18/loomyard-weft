```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I map each change in the diff to the Goal points it builds.

**Decisions.** The record is a decision record alone, with no `Added after Discussion` entries.
- G1: send a question the answerer may never settle, such as a raddle approval, straight to the orch.
- G2: send the orch one item per question, not a run post beside it.

**Changes and the decision each traces to**
- **C1 — relay routing.** `internal/relayengine/answerer.go` adds `answererMaySettle` and the early return in `offerAnswerer`. It traces to G1.
- **C2 — new `agentname.RoleRaddle` constant.** `internal/agentname/agentname.go`, plus `raddleRole = agentname.RoleRaddle` in `internal/loomengine/raddletable.go:21`. This is forced by C1: the relay needs the role name, and PATTERN-code-conventions keeps one named constant per name. It is not new scope.
- **C3 — relay test.** The raddle-question block in `internal/relayengine/answerer_test.go:208-222` and the `raddleStrand` constant. Forced by C1.
- **C4 — no waiting notice in parent mode.** In `internal/loomcli/raddleverbs.go`, `raddleProposeVerb` computes `needsNotice` with a check on the mode. The parent-mode notice line is gone, and the doc comment and cobra long text are updated. It traces to G2.
- **C5 — `raddle-approve` needs no notice in parent mode.** `internal/loomcli/raddleverbs.go:186` and the doc comment. Forced by C4: without it, approval in parent mode would always be refused.
- **C6 — loomcli tests.** `raddleverbs_test.go`: the propose subtest is reworked and the `AParentModeProposeNeedsNoNotice` row added. Forced by C4 and C5.
- **C7 — parent-mode rules for the raddle agent.** `raddleModeRules` in `internal/loomengine/raddletable.go:87-92` drops "tells your parent that a proposal waits" and names the ask as the one message. Forced by C4, since the old text became false.
- **C8 — orch contracts.** The index line in `contracts/orchrole/orch-role.md:43-44` and the rewrite of `contracts/orchrole/role-raddle-split.md`. Forced by C1 and C4: the "waits for your approval" line no longer exists, and the ask now arrives without an answerer's hand-on.
- **C9 — answerer stencil.** `contracts/stencils/autonomy/autonomy-answerer.md` drops the raddle hand-on bullet. Forced by C1, since the answerer no longer receives these questions.
- **C10 — docs.** `docs/overview.md` (two hunks) and `internal/relayengine/doc.go:40-41`. Forced by C1 and C4.

**Decisions and the changes that build them**
- **G1** is built by C1, with C2, C3, C8, C9 and C10 following from it. The "such as" in G1 implies a class of questions. In the answerer stencil's hand-on list, the raddle bullet was the only kind the answerer must always hand on; every other bullet is a judgement call. So routing by the raddle role covers the class, and no gap remains.
- **G2** is built by C4, with C5, C6, C7, C8 and C10 following from it. The second item, the answerer's hand-on, is removed by G1's C1. Together they leave one item per question.

**Findings:** none. Every change traces to G1 or G2 or is forced by one that does, and both Goal points are built. The commit carries no `Pattern-Departure:` trailer, and no change needs one.

Tool calls: none. My context already held the diff, the decision record, the board entry and the answerer stencil.
