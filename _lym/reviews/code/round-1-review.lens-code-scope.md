```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I trace each change in the diff to the board entry's Goal points and look for changes or goal points with no match.

**Decisions** (the answer key is the decision record alone; it has no `Added after Discussion` entries):
- **G1**: find out whether the CLR crash comes from the host's `dotnet` under parallel load or environment, or from something the red-first checkout hands it.
- **G2**: if the crash is the host's, the test tells a crashed toolchain apart from a wrong red-first verdict instead of failing as one.

**Per change:**
- **C1** — `internal/gatecli/build.go`: the shared build gets one rerun after a crash signal, split into `runBuild`, `runBuildOnce` and `buildAttempt`. Traces to no goal point (see F1). G2 asks the test to tell the two apart. G1 asks for a finding. Neither asks to change how `lym gate test` runs the build on every hub.
- **C2** — `internal/gatecli/redfirstdotnet.go` `noTestRanReason`: the reason now names the crash signal. Traces to G2, because the test needs a mark to detect.
- **C3** — `internal/gatecli/redfirstdotnet_integration_test.go:106-108`: a crash-specific `Fatalf`. Traces to G2, but builds it only partly (see F2).
- **C4** — `internal/gatecli/tierrun.go` `runnerCrash` now calls `crashSignalOf`, and `cmd/lym/filelength_test.go` lowers the ratchet. Forced by C1 and C2 extracting the shared helper.
- **C5** — wording edits in `internal/gatecli/doc.go`, `internal/gateslot/{config.go,runlog.go,template.yaml,tiers.go}`, `docs/dotnet-hub.md`, `docs/overview.md` and `pattern/PATTERN-gate-slot.md`. Forced by C1: they describe the new rerun.
- **C6** — the new step in `internal/gatecli/test_integration_test.go`, with its stand-in env and marker. Test of C1, forced by C1.
- **C7** — the new row in `internal/gatecli/redfirstdotnet_test.go`. Test of C2, forced by C2.

**Per decision:**
- **G1**: no change builds it. Only the commit message and `_lym/landing/summary.md` assert that the crash is the host's (see F3).
- **G2**: C2 and C3, plus C7. They cover only the path where the build crashes twice (see F2).

**Findings**

F1
- severity: MEDIUM
- class: scope
- location: `internal/gatecli/build.go:45-75` (`runBuild`)
- summary: The production rerun of a crashed shared build traces to no Goal point. Every `lym gate test` and red-first call on every hub now reruns a build that a crash signal ended. The Goal asks for an investigation (G1) and for the test to tell a crash apart (G2), not for gate behaviour to change. The rerun also hides a single crash from the test instead of telling it apart.
- evidence: `_lym/discussion/decision-record.md:17-20` (Idea); `build.go:50-66`.

F2
- severity: MEDIUM
- class: scope
- location: `internal/gatecli/redfirstdotnet_integration_test.go:106`
- summary: G2 is built only for a build that crashed twice. A tier run that crashes twice after a good build still fails the test as a wrong verdict. In that case the call closes with the runner-crash line, so `judgeDotnetRedFirst` finds `crashed`. It sets `noTestRan` false and returns the unjudged exit, and `noTestRanReason` is never reached. The envelope is then "the tiers exited 134 on the base … judged none". It lacks "as its toolchain crashed", so the test falls through to the `want exit 0` error.
- evidence: `internal/gatecli/redfirstdotnet.go:347-349` and `:136-142`; `internal/gatecli/redfirst.go:301-302`; `internal/gateslot/runlog.go:418-426`.

F3
- severity: LOW
- class: scope
- location: commit `cc4fcbb15`, and `_lym/landing/summary.md:5` and `:31-32`
- summary: No change or evidence settles G1. The only support for "the crash is the host runtime's" is that the crash did not repeat. Nothing rules out what G1 names: parallel load or environment, versus something in the red-first checkout. One later pass does not separate the two.
- evidence: `_lym/discussion/decision-record.md:19`; commit message of `cc4fcbb15` ("The same tree builds on the next try, so the crash is the host runtime's").

**Tool calls**
- One `grep` of `FindRunnerCrash`, `RunnerCrashLine` and `redFirstVerdictExit` in `internal/gateslot` and `internal/gatecli`. My context did not hold how red-first judges a tier run that crashed twice, and F2 depends on it.

I created no throwaway repositories.
