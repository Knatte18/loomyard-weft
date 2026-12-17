---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md#Design decisions
    summary: Commit 510bd5f26 changes the cleanup verb's production code and tests, which no goal point of the decision record asks for, and the change description never mentions it
    fix: "Keep the commit, since Command() still sweeps the user's temp root and the tests no longer depend on the machine's shared temp root. In _lym/landing/summary.md, add one bullet under `## Design decisions` saying that the cleanup verb now takes its temp sweep as a parameter (commandSweepingTemp in internal/cleanupcli/cli.go), with Command() passing the user's temp root and the cleanup tests passing a sweep that finds nothing. The bullet says this was done because those tests failed on a directory owned by a subordinate id that another package's test had left in the shared temp root, and that `lym cleanup` itself behaves as before."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: internal/tendercli/cli_test.go:213
    summary: TestPauseAndResume_WriteLiftAndRefuseOverTheHub now also proves that a revive mails the orch about each session it leaves stopped, but its name still covers pause and resume only
    fix: "Rename TestPauseAndResume_WriteLiftAndRefuseOverTheHub at internal/tendercli/cli_test.go:213 to TestPauseResumeAndRevive_WriteLiftRefuseAndTellOverTheHub. Update the one place the change description names the test, the last bullet under `## Design decisions` in _lym/landing/summary.md. The measurement reports under docs/research/speed/ record past runs and keep the old name."
  - id: F3
    severity: NIT
    class: consistency
    origin: handler
    location: internal/cleanupcli/segments.go#sweepUserTemp
    summary: The doc comment of sweepUserTemp defines it in terms of another named symbol (the tempSweep type), not on its own terms
    fix: "Replace the doc comment of sweepUserTemp in internal/cleanupcli/segments.go with: `// sweepUserTemp finds the temp directories dead lym processes left in the current user's temp root, which every lym process on the machine shares, and removes them when apply is true.`"
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/cleanupcli/cleanup_integration_test.go:1
    summary: The file header does not say that the file's tests run the cleanup command with a stand-in temp sweep that finds nothing
    fix: "Replace the two header lines of internal/cleanupcli/cleanup_integration_test.go with: `// cleanup_integration_test.go drives \"lym cleanup\" through clihelp.ExecuteIn over a hubforge hub seeded with leftovers.` and `// Its temp segment runs a stand-in sweep that finds nothing, since the user's temp root is shared by every test binary on the machine.`"
---

### [LOW] The cleanupcli change is outside the task's scope and the change description leaves it out

**Location:** `_lym/landing/summary.md`, `## Design decisions`; the change itself is in `internal/cleanupcli/cli.go:17-23` and `internal/cleanupcli/segments.go:69-91`.

**Issue:** The amended board entry covers only `lym tender revive` and how it reports a skip.
Commit 510bd5f26 changes the cleanup verb's production code so that its temp sweep can be injected, and the tests now use a sweep that finds nothing.
No traced change forces it, and no `Pattern-Departure:` trailer explains it.
The change itself is sound:
- `Command()` still passes `sweepUserTemp` (`cli.go:18`), and the temp segment turns the report into output exactly as before (`segments.go:170-190`).
- The commit message names the failure it fixes, and its two `Loosened-Check:` trailers name both verb tests and the observed `permission denied` error.
- `TestPrimeSegments` never ran the temp segment, so its argument change weakens nothing and needs no trailer.
- `lymtemp`'s `TestSweep` still covers the sweep itself.

The commit does fix the root cause of the cleanup tests' failure: they depended on the machine's shared temp root.
The directory the commit message traces to `TestAnOwnUserRunnerTakesRunsOverThePeerLink` is a separate defect in another package, and this diff leaves it alone.
What the diff does lack is any account of the change: `summary.md` describes only the revive work, so a reader of the landing never learns that the cleanup verb's code changed.

### [LOW] The host test's name no longer covers everything it proves

**Location:** `internal/tendercli/cli_test.go:213`

**Issue:** Commit d0aa245a4 moves the stopped-session notice checks into `TestPauseAndResume_WriteLiftAndRefuseOverTheHub`.
Those checks are the not-told reason, the parent-told report, and the mail's sender and subject.
The fold keeps every assertion and precondition of the deleted test, with the locals renamed `revived` and `mails`.
None of the state the earlier steps leave behind (the Bolt hold, the hub's live bolt-hold pause entry, the extra board task, the cleared strand variable) changes what those checks prove:
- `deps.RecordPath` is a fresh file, so revive never reads the hub's pause record.
- No earlier step records an orch state or a reed strand, so the "no orch" precondition holds.
- The creel daemon starts only after every earlier step, so the filtered log holds only the notice.

The file header now describes the in-process creel daemon, and its note about which tests run in parallel still holds.
The test's name, though, names pause and resume only, while it now also proves the revive notice, a separate behaviour.
The repository's test-naming rule says a name describes the behaviour the test checks.

### [NIT] The `sweepUserTemp` doc comment leans on another symbol

**Location:** `internal/cleanupcli/segments.go#sweepUserTemp`

**Issue:** The comment reads "sweepUserTemp is the tempSweep over the current user's temp root".
Scribe's self-contained rule says a doc comment states what its symbol does without leaning on another named symbol.
Here the reader needs the `tempSweep` type's comment to learn what the function does.

### [NIT] The integration test file's header leaves out the stand-in temp sweep

**Location:** `internal/cleanupcli/cleanup_integration_test.go:1`

**Issue:** The header says the file drives `lym cleanup` over a hub "seeded with one leftover for every segment".
Since 510bd5f26, both tests run `commandSweepingTemp(sweepNoTemp)`, so the temp segment sweeps nothing.
The header's "every segment" was already loose before this change, since the buildcache segment skips under the none scoper.
Even so, the stand-in sweep is now the main thing a reader of the file needs to know, and the header does not name it.

## Rejected

- The merge resolution in `docs/research/README.md` and `docs/research/area-trial-sandboxes-round-3.md` keeps both sides' lines, in the same order and with the same wording in both files, so the index entry and the preamble still agree. No finding.
- The cleanup verb tests no longer exercise the real temp sweep or the `Command()`-to-`sweepUserTemp` wiring. Both trailers name this loosening with an observed cause, and the wiring is a one-line pass-through. A test per helper would break the test-economy rule. No finding.
