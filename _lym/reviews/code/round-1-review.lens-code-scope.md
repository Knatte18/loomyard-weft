```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points of the decision record (decision record alone; it has no `Added after Discussion` entries).

**Decisions (Goal points under `## Goal`)**
- G1: Establish why the brokered commit's host git start found the namespaces layer missing while a pane start had it, and fix that cause.
- G2: The refusal for a layer missing now under an approved policy names that case and its repair, and does not say the policy is missing or not approved.
- G3: The shipped policy is not widened, and no layer the approval enforced is dropped.
- G4: lym installs and approves no policy itself; the approval stays the operator's.

**Changes → decision**
- C1, the retry on a replaced binary: new `internal/tenting/missinglayer.go` (`MissingLayer`, `StartThroughReplacement`); `tenting.go` `runCheck`/`runCheckOnce`; `gitexec/runner.go` `startOnce`/`startShell`. Traces to G1.
- C2, the refusal of its own: `tenting/hostgit.go` `HostGitStartRefusal`; `fabricengine/hostgit.go` `checkHostGitStartUnder` and `asRefusal` call it. Traces to G2.
- C3, the new subtest in `fabricengine/broadhostgit_linux_test.go` and its file header line. Forced by C1 and C2.
- C4, docs and comments: `docs/overview.md`, `fabricengine/doc.go`, the `CheckHostGit` doc comment, the `tenting.go` package doc and `pattern/PATTERN-tent-git-writes.md` background. Forced by C1 and C2, since each describes the changed behaviour.
- C5, the research preamble and index: `docs/research/area-trial-sandboxes-round-3.md` outcome and `docs/research/README.md` entry. Forced by the research-preamble rule for a change that acts on the study.

**Decision → changes**
- G1: C1, but only in part (see finding 1).
- G2: C2.
- G3: C1. Each new start runs the whole policy and approval again, and no policy file is touched.
- G4: built, with no change needed. No change installs or approves a policy, and the C2 text tells the operator to answer no at approve.

No change traces to no decision, so there is no unrequested scope.

**Findings**

1. MEDIUM · decision · `internal/tenting/missinglayer.go:30-37`
   - Summary: G1 asks to fix the cause, but the diff only works around it in lym's own waited starts.
   - The cause is tenter's namespaces probe, which reads `/proc/self/exe` and mounts that path. That path is gone once an install has renamed a new binary over it. The probe is in `github.com/Knatte18/tenter` v0.10.0, `cli/namespace_linux.go:49-53`, and it is unchanged.
   - Starts lym does not wait on are left exposed: pane launch and revival through `confinement.Argv` (`internal/claudecli/machine.go:388`) and `internal/hardencli/cli.go:76`. The change description says so itself: "A session's own start in a pane can still meet a replacement in the same short window".
   - The real fix lies in the tenter module, outside this repository. That makes this a call for the parent, not the fixer.
   - Fix: leave the code in place and defer to the run's parent. The parent either rules that the workaround meets "fix that cause", or files a board note for a probe fix in tenter that does not depend on the binary's path.
   - Evidence: `_lym/discussion/decision-record.md` Goal ("Establish why … and fix that cause"); `_lym/landing/summary.md` "Design decisions"; tenter `cli/namespace_linux.go:49-53`.

Tool calls: none. The inherited context already held everything this lens needed.

Throwaway repositories created: none.
