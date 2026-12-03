```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, I traced what it forces outside its own lines and checked whether the diff leaves any of it wrong.

**Per change: the affected set, and whether it is covered**

- **New `CatchUpRun.Detached` field** (`internal/dobbyengine/catchup.go`). It is built only in `readRunForCatchUp` (`internal/battencli/catchup.go:263-275`) and read only by `CatchUp`'s new case. The test fakes in `catchup_test.go` and `loop_catchup_test.go` set it. Covered.
- **New `CatchUpReport.Detached` field**:
  - `catchUpSucceeded` (`catchupwait.go:131`) clears per-run memory over the Pushed, HandedOver and OwnedHere lists. Detached runs are also in OwnedHere, so their memory is cleared too. Covered.
  - `reportDetached` reads the new list. Covered.
  - `catchUpRun` (`internal/battencli/catchup.go:54`), the hand pass's own catch-up, reads only `HandedOver`. A pass over a detached run now goes ahead, where before it was refused with `PassExitCatchUpRefused`. That matches the goal. Covered.
  - Doc: `internal/dobbyengine/doc.go:499-507` is updated. Covered.
- **`readRunForCatchUp` now reads the detach state.** Its callers are `HubCatchUp`'s `ReadRun` seam, used by both the dobby and the hand pass (`wire.go:951`). Its doc and the `HubCatchUp` doc are updated. The callee `fabricengine.ReadDetachState` is only read, which `PATTERN-fabric-boundary` allows. Covered.
- **New dobby notice and log line** (`reportDetached`). Its test is `loop_catchup_test.go` (a substring check on "r1 has a detached HEAD"). I found no other fixture or doc that quotes the wording. `PATTERN-hub-events` is not engaged, because the sibling catch-up notices in `catchUpFailed` record no hub event either. Covered.
- **New `daemon.catchUpDetached` state.** It is written only by `reportDetached`. It is in memory only, so a dobby restart re-posts once, which matches the doc's "posts again only after a catch-up stops listing it" as far as one process goes. Covered.
- **Wording of `contracts/orchrole/orch-role.md:343-344`.** The existing rule at 341-342 ("checkout … stays until the run's Code-Review loop ends") is kept, and the new line builds on it without contradicting it. Covered.
- **Wording of both darn make-change fragments.** The new line sits between "ask your parent …" and "Run only the calls your parent's answer allows". Every existing rule is kept. Covered.
  - The related stencil `contracts/stencils/webster/webster-body-implementer.md:173-175` mentions a checkout the parent made for a before measurement. It has no section for planning or asking about measurement calls, so it is outside "planning and granting". Not a finding.
- **Repository rule documents.** `pattern/PATTERN-owner-machine.md:54-85` describes the catch-up at a level the change does not make stale; it still names `TestCatchUp` and `TestRun_CatchUp`, which both still exist. `docs/overview.md:900,999` describe the catch-up generically and are still accurate. No declared PATTERN changes were rendered into the directive. Covered.
- **Commit messages.** The range has no `Pattern-Departure:` or `Loosened-Check:` trailer. b2689a193's `Root-Cause:` names the defect the fix removes: the catch-up pushed every ahead run, and a hand-detached push failed the whole catch-up. Covered.

**Findings:** none.

**Throwaway repositories created:** none.

**Tool calls**
1. Grepped for consumers of `CatchUpReport` and constructions of `CatchUpRun`, and for prose on before measurements in contracts, docs and pattern. My context had no list of consumers outside the diff.
2. Grepped the webster implementer stencil, the callers of `c.catchUp()`, and the catch-up lines of `PATTERN-owner-machine`, to find stencils and rule documents the manifest lacked.
3. Read the `catchUpRun` consumer, the implementer stencil's checkout passage and the pattern background's catch-up section, to judge whether each is left stale.
4. Grepped for other stencils that plan measurement calls, to see whether any granting or planning stencil lacks the new line.
5. Grepped contracts and docs, outside research, for prose describing the catch-up, to find docs the change could make stale.
6. Read the catch-up lines of `docs/overview.md` to check them against the new behaviour.
