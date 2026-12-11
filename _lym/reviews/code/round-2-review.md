---
verdict: APPROVED
findings:
  - id: N1
    severity: MEDIUM
    class: design
    location: internal/shuttleengine/promptengine_enforcement_test.go#promptEngineViolations
    carries: F3
    summary: "The two guard exemptions of internal/loomcli/brokerrun.go (handWrittenForwarder in promptengine_enforcement_test.go and skippedPlaces in internal/shuttleparity/producers_test.go) still carry no Loosened-Check trailer on any commit of the range, though the arbiter ruling arbiter-r1-31f704 asks for a new commit with one trailer per test."
    fix: "Add one new commit on the branch, with no code change if none is needed and never a history rewrite, whose message carries two Loosened-Check trailers: one naming TestPromptEngineRule and the brokerrun.go exemption (handWrittenForwarder in internal/shuttleengine/promptengine_enforcement_test.go), one naming TestLaunchSpecLiterals_AreListed and the brokerrun.go exemption (skippedPlaces in internal/shuttleparity/producers_test.go). State in each trailer as the cause that shuttleSpecOf in internal/loomcli/brokerrun.go copies a spec its caller produced, field by field, and builds none. The only Loosened-Check trailer in the range today is on c6ebdc3a9 and names the RemoveStrand allowlist test. Unverified: that git accepts an empty commit in the fixer's session, which decides whether a trivial doc touch is needed to carry the message."
  - id: N2
    severity: LOW
    class: design
    location: internal/strandbroker/handlerfacts.go#brokeredRuns
    carries: F4
    summary: "The F4 fix covers an unreadable result.json only. runnerLive still returns the runproc.List error from brokeredRuns, so an owner directory under the hub's runproc root that cannot be listed (request.Owner comes from each run's request file) still aborts facts() and fails every broker verb for every caller."
    fix: "In internal/strandbroker/handlerfacts.go brokeredRuns, treat a runnerLive error as brokeredRuns treats a ReadRunResult error: log it at Warn through logger with the run id and the error, and continue with that run left out of the list instead of returning the error. runnerLive keeps its signature. Add one row to the broker tests only if a stand-in for a failing runproc.List already exists in internal/strandbroker; otherwise add none, since the rule is a single branch. Unverified: whether runproc.List can fail for an owner that has records, beyond a directory read error, which this review read only to its os.ReadDir failure arm."
  - id: N3
    severity: LOW
    class: decision
    location: pattern/PATTERN-lym-files.md
    carries: F8
    summary: "Commits 80e9816a and 628974f1 carry Pattern-Departure trailers naming PATTERN-lym-files, which already places the broker run directory and the identity directory under the per-user state directory; the arbiter ruling arbiter-r1-2178dd accepts them as harmless, but no added entry in the plan or record lists the decision, so the held finding stays open."
    fix: "Leave the trailers in place and change no code. Either accept the trailers as harmless, as arbiter-r1-2178dd rules, which the run's parent records as an added entry so this finding resolves, or build what is missing: a rewrite of the two commits, which the run refuses, so the only reachable choice is acceptance."
prior:
  - id: F1
    status: resolved
    answer: "websterRunResult in brokerrun.go records pass or fail from the run's Gate and TestWebsterRunResult_RecordsTheGateVerdict asserts it per row. A loom step and the arbiter keep the verdict in Answer, the envelope, which the fix allowed."
  - id: F2
    status: resolved
    answer: "requireTentedRelaunch arms through armForRecipe with servesLoomOnly false, so armAt skips refuseUnservedRecipe, and TestBrokerRunCmd_RelaunchesInAPairOfAnyRecipe reaches the replay with a batten seed."
  - id: F3
    status: open
    answer: "No commit of the range carries a Loosened-Check trailer for either test; carried as N1."
  - id: F4
    status: open
    answer: "The unreadable-result path is fixed, but runnerLive still fails the whole verb; carried as N2."
  - id: F5
    status: resolved
    answer: "spawnRunner reads the run root before cmd.Start; only Register, which has a side effect and kills the runner on failure, runs after it."
  - id: F6
    status: resolved
    answer: "list logs a runDirOf error at Warn and continues with that strand's RunDir empty."
  - id: F7
    status: resolved
    answer: "checkSpecRequest refuses an unknown DisplayAnchor with RuleSpecField, and TestDecide has the UnknownDisplayAnchorRefused row."
  - id: F8
    status: open
    answer: "No added entry settles it; carried as N3."
  - id: F9
    status: resolved
    answer: "doc.go and the docs/overview.md line now scope the no-I/O claim to the rules and name the handler as the shell."
  - id: F10
    status: resolved
    answer: "The run verb's RunE calls runAndSync, the body RunAndSync shares."
---

## Focus verdicts

1. Gate verdict: webster records it in `RunResult.GateVerdict` (`websterRunResult`), pinned by a table test of that helper.
   `loom-step` and `loom-arbiter` keep the verdict in `Answer`, so the field is not removed and the kinds are consistent with the fix text.
   No broker-run test drives a kind to a verdict, since that needs a live provider session; not a defect.
2. Recipe refusal: `requireTentedRelaunch` arms with `servesLoomOnly` false, so an ungated start, a replay and an account relaunch skip `refuseUnservedRecipe` and reach `RequireTenter`.
   The tenter check in `runBrokered` runs before dispatch.
   `TestBrokerRunCmd_RelaunchesInAPairOfAnyRecipe` covers replay on a batten seed; the other two share the helper.
3. Whole-verb failures: a result or request failure of one run directory and a `runDirOf` failure of one strand no longer fail a verb.
   A `runnerLive` failure still does (N2).
   In `spawnRunner` every step that can fail without side effects now runs before `cmd.Start`; only `Register` follows it, and it kills the runner on failure.

### [MEDIUM] Guard exemptions still lack their Loosened-Check trailers

**Location:** internal/shuttleengine/promptengine_enforcement_test.go#promptEngineViolations
**Issue:** The ruling keeps both exemptions of `brokerrun.go` and asks for a new commit with a trailer per test; none exists in the range.

### [LOW] An unlistable runner owner still fails every broker verb

**Location:** internal/strandbroker/handlerfacts.go#brokeredRuns
**Issue:** `runnerLive` returns the `runproc.List` error, and `brokeredRuns` passes it up to `facts()`.

### [LOW] Pattern-Departure trailers held for the parent

**Location:** pattern/PATTERN-lym-files.md
**Issue:** The trailers name an entry whose text already admits the change; the arbiter accepted them, and no added entry records it.
