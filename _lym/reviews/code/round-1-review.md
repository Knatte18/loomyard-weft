---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/redfirstdotnet_integration_test.go:106
    summary: TestGateRedFirst_Dotnet tells a crashed toolchain apart only when the shared build crashed twice; a dotnet test run that crashes in its run and its rerun after a good build still fails the test as a wrong red-first verdict
    fix: "In TestGateRedFirst_Dotnet, before the crash check at line 106, take `_, runnerCrashed := gateslot.FindRunnerCrash(out.String())` (add the import github.com/Knatte18/loomyard/internal/gateslot; the file is package gatecli and FindRunnerCrash is exported). Widen the condition to `code != 0 && (strings.Contains(envelope, \"as its toolchain crashed\") || runnerCrashed)`, and change the Fatalf text to say the host's dotnet crashed in the build or the test run and in its rerun, which is no red-first verdict. The runner-crash closing line reaches out.String() because the verb's stderr is written into out, as the reported failure shows the build summary line there. Unverified: that the test still fails once the crash classification is broken, since no run can force a real CLR crash."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/build.go#runBuild
    summary: The rerun of a crashed shared build changes `lym gate test` on every hub, while the board entry asks only to find the crash's cause and to make the test tell a crashed toolchain apart from a wrong verdict
    fix: "Defer to the run's parent, who chooses one of two: accept the gate-wide rerun of a crashed shared build as in scope, as the change description argues, and keep build.go, its docs and its test step as they are; or drop it, reverting runBuild to a single run (build.go, the doc lines in internal/gatecli/doc.go, internal/gateslot/config.go, runlog.go, template.yaml, tiers.go, docs/dotnet-hub.md, docs/overview.md, pattern/PATTERN-gate-slot.md, and the new step in test_integration_test.go), and keep only the red-first reason and the integration test's crash check."
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:5
    summary: "The change description and the first commit assert the crash is the host runtime's, but the branch shows no evidence beyond the crash not repeating; the Idea's question, host load or environment versus something the red-first checkout hands the build, is not answered"
    fix: "In _lym/landing/summary.md, replace line 5 and the third Design decisions bullet (lines 31-32) with what the branch can show: the crash was seen once in the reported run and did not repeat; the cause, host load or environment versus the red-first checkout, was not established; the rerun and the crash wording handle either. Name no pass or occurrence count the branch holds no record of."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/template.yaml:17
    summary: The shared_build key's description still says the build runs once per call on this machine, while the build key's description on line 56 now says a crashed build on this machine runs once more
    fix: "In internal/gateslot/template.yaml line 17, inside the shared_build parenthesis, after `once per call on this machine` add `, once more when a crash signal ended it,` so it matches line 56."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/cli.go:178
    summary: The rerunDelay docs name only a tier's rerun, but runBuild now waits rerunDelay before a crashed build's rerun too
    fix: "In internal/gatecli/cli.go, change the rerunDelay field comment at line 178 and the newCommand parameter line at line 67 to say it is how long a tier waits before its one rerun after a resource shortage or a crashed test runner, and how long the shared build waits before its one rerun after a crash signal."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/run.go:546
    summary: The buildDone field doc says it is set once the build step's shell starts, but runBuild now clears it again when the crashed build's rerun could not start
    fix: "In internal/gatecli/run.go line 546, extend the buildDone comment with a second line saying it is cleared again when the rerun of a crashed build could not start its shell."
---

### [MEDIUM] The integration test tells apart a crashed build only, not a crashed test run

**Location:** `internal/gatecli/redfirstdotnet_integration_test.go:106`

**Issue:** The new check matches `noTestRanReason`'s crash wording, which a call reaches only when the tier was blocked by a build that crashed in its run and its rerun.
A `dotnet test` run on the base can abort the CLR the same way.
When it does so in its run and its rerun, the call closes with `gateslot.RunnerCrashLine`, `judgeDotnetRedFirst` sets `noTestRan` false (`internal/gatecli/redfirstdotnet.go:347-349`), and the envelope is `redFirstVerdictExit`'s unjudged text (`internal/gatecli/redfirst.go:301`).
The test then fails at line 110 as a wrong verdict, which is what the board entry's Idea asks it to stop doing.

### [MEDIUM] A gate-wide build rerun the board entry does not ask for

**Location:** `internal/gatecli/build.go#runBuild`

**Issue:** The board entry asks to find whether the crash is the host's and, if so, to make the test tell a crashed toolchain apart from a wrong verdict.
The diff instead adds a production rerun of every crashed shared build in `lym gate test`, on every hub, with docs and PATTERN background to match.
The change is coherent and mirrors the tier rerun, and the change description argues for it, but nothing in the answer key licenses changing the gate itself.
Keeping or dropping it is the parent's call.

### [LOW] The host cause is asserted, not shown

**Location:** `_lym/landing/summary.md:5`

**Issue:** The Idea's first step is to find whether the crash is the host's `dotnet` under load or environment, or something the red-first checkout hands it.
Commit `cc4fcbb15` says "The same tree builds on the next try, so the crash is the host runtime's", and the summary says the same tree passed later.
The branch carries no run or record of that pass, and one later pass does not separate host load from the checkout's environment.
The commit message cannot be changed, so the fix lands in the change description.

### [LOW] template.yaml's shared_build line still says once per call

**Location:** `internal/gateslot/template.yaml:17`

**Issue:** The diff added the rerun to the `build` key's description at line 56 and dropped "once" from `Tier.SharedBuild`'s doc, but left the sibling `shared_build` description stating "once per call on this machine".

### [LOW] rerunDelay's docs omit the build rerun

**Location:** `internal/gatecli/cli.go:178`

**Issue:** Both `rerunDelay` docs (`cli.go:67` and `cli.go:178`) describe a tier's wait only, while `runBuild` (`build.go:52-55`) now waits the same delay.

### [LOW] buildDone's doc omits its reset

**Location:** `internal/gatecli/run.go:546`

**Issue:** `build.go:62` sets `buildDone` back to false after the first attempt set it, and the field doc still says only that it is set once the shell starts.

## Rejected

- The ctx-cancelled-during-delay path: the first attempt's summary prints and the tier is blocked and halts, which is correct.
- A rerun refusal leaving the first crashed record on file without a summary line: every build-record reader skips build records or only counts them (`report.go:254`, `detachwait.go:107`, `chooser.go:325`), and the refusal halts the call.
- `report.go` counting two build runs and both walls: both runs took that time, so the totals are right.
- `buildFailedRun` reading a log that opens with the preface: the line only shows among the unparsed lines of a short log, where it explains the rerun.
- `crashSignalOf` rerunning a build whose own code crashed under a signal, such as a source generator: the rerun repeats the crash and the second exit decides, costing one build.
- The claim "Without the fix, the gate exits 134 and the tier is blocked" in the summary: it follows from the base's `runBuild`, which ran once and blocked opted-in tiers on any non-zero exit.
- The `Root-Cause:` trailer: it names the defect the diff removes in gate behaviour; whether that behaviour was asked for is F2's question.
