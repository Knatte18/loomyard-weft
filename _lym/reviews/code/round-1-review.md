---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/weaverengine/resume.go#resumeAttempts
    summary: "The resume of an in-flight attempt never checks for edited done cards, and the post-batch restamp then adopts such an edit, so a change to a done batch's card is accepted unseen"
    fix: "In `resumeAttempts`, directly after the `keepBegunBatches` call and before the loop over `open`, add `if err := checkDoneCardsUnedited(deps, plan, st); err != nil { return \"\", err }`. The function is in the same package, in `run.go`, and only reads. The refusal then reaches `Run` through `resumeStrands` and `stopOn`, as the `keepBegunBatches` refusal does, with nothing saved."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/weaverengine/verify.go#fixCommitLines
    summary: "Once added cards are built after a verify stop, the run summary drops the `fix:` commits and `Pattern-Departure:` trailers of every fixer that ran before them, since it lists only the commits after the last batch's end"
    fix: "Keep the lines of earlier fixers before a new batch moves `State.LastEnd`. Add an optional field to `State` in `internal/weaverengine/state.go`, such as `FixCommits []string` with the tag `json:\"fixCommits,omitempty\"`, documented as the summary lines of the verify fixers' commits that precede a later batch. In `beginBatch` (`internal/weaverengine/run.go`), inside the branch that creates a new `BatchState`, when `len(st.Fixers) > 0`, append to it the lines `fixCommitLines(deps, st)` returns, and return its error; the save at the end of `beginBatch` stores them with the batch record, so a batch adds them once. In `writeSummary`, write the lines of `st.FixCommits` before those `fixCommitLines` returns. Update the doc comments of `beginBatch` and `writeSummary`. Unverified: how a test would show it, since the fixture's `fakeGit.CommitLog` ignores its range and returns every commit."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/weaverengine/doc.go:96
    summary: "The package doc says a verify that fails again gets one fixer on the last rung, which is false after a verify stop re-entered with added cards when the ladder is spent"
    fix: "In `internal/weaverengine/doc.go`, limit the sentence \"Any other stopped batch, or a verify that fails again, gets one attempt or fixer on the last rung.\" to a verify re-entered with no card left to build. After the sentence \"A verify stop re-entered over a plan with cards still to build is cleared too.\", add that the fixers that ran before it still count toward the ladder, so a verify that fails after those cards stops the row when every rung is spent."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/weaverengine/resume.go#keepBegunBatches
    summary: "The docs of the re-entry name a changed card set and an edited done card as refused, but not the third refusal, a begun batch's card that now depends on a card that runs after it; the doc of `resumeAttempts` names neither the new partition nor any refusal"
    fix: "In `internal/weaverengine/resume.go`, add to the doc comments of `keepBegunBatches` and `reenter` that a plan in which a card of a kept batch depends on a card outside the kept batches is refused too. Add the same to the sentence in `internal/weaverengine/doc.go` that opens \"A plan that changes the card set of a begun batch\". In the doc comment of `resumeAttempts`, say that with an attempt to resume it first records the partition the plan now runs as, and that it refuses the plans the re-entry refuses for their cards, the edited done card of F1 included."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The blast radius names weaver alone, but the diff also replaces the batch-keeping code Webster's rebaseline runs, so a fault in the shared function breaks Webster too"
    fix: "In the `## Merge danger` section of `_lym/landing/summary.md`, change the line `**Blast radius:** weaver` to `**Blast radius:** implementers`."
---

The diff does what the board entry asks.
A stopped Weaver run takes cards added after its recorded batches, keeps the begun ones, and shares one function with Webster's rebaseline.
No finding blocks it.
The review rests on reading and tracing the code; I ran no test.

### [MEDIUM] The in-flight resume adopts an edit to a done card

**Location:** `internal/weaverengine/resume.go`, `resumeAttempts`

**Issue:** The board entry asks that Weaver still refuse a change to a card of a done batch.
`reenter` does so through `checkDoneCardsUnedited`, but `resumeAttempts` compares card ids only.
Take batch 1 done and batch 2 in flight at a crash, then a plan that gains card 3 and edits the text of card 1.

1. The probe finds batch 2's run and the attempt passes.
2. `PostBatchChecks` calls `RestampFingerprint` after binding, with no condition (`internal/runplan/postbatch.go`).
3. That call moves card 1's recorded hash to the edited file's hash and records the edited plan as the baseline (`internal/runplan/fingerprint.go`).
4. `adoptPlan` then sees an equal fingerprint and returns before its own check.

The edit is never refused, and the batch record claims card 1 was built from text it was not built from.
Before the diff, the added card alone stopped this plan.
The same edit without an added card already slipped through.
The change description says such a plan is refused, which is false on this path.

### [MEDIUM] The run summary loses the commits of fixers that ran before added cards

**Location:** `internal/weaverengine/verify.go`, `fixCommitLines`

**Issue:** `fixCommitLines` reads the commits between `State.LastEnd` and HEAD.
`endAttempt` moves `LastEnd` whenever a batch attempt ends.
A verify stop now goes back to batching when the plan holds an unbuilt card, so a batch can follow the fixers.
After it, `## Verify gate fixes` still lists each earlier fixer, but not its `fix:` commits or its `Pattern-Departure:` trailers.
The new batch does not report them either, since its own departures are read from its start commit, which lies after the fixes.

### [LOW] The package doc promises a last-rung fixer the new path does not give

**Location:** `internal/weaverengine/doc.go:96`

**Issue:** The re-entry of a verify stop with added cards clears the stop record.
`finishRun` gives the extra last-rung fixer only while an unentered verify stop is recorded, so a spent ladder stops the row at once.
The change description says this, and the package doc says the opposite.

### [LOW] The docs leave out the dependency refusal and what the resume records

**Location:** `internal/weaverengine/resume.go`, `keepBegunBatches`

**Issue:** `runplan.KeepBegunBatches` also refuses a plan in which a kept card depends on a card outside the kept batches.
The docs of `keepBegunBatches` and `reenter` and the package doc's re-entry paragraph name only the other refusals.
The doc of `resumeAttempts` still says only that it resumes the attempts, though it now replaces the recorded partition and can refuse the plan.

### [LOW] The blast radius leaves out Webster

**Location:** `_lym/landing/summary.md`, `## Merge danger`

**Issue:** `rebaselineBatches` in `internal/websterengine/rebaseline.go` now gets its kept batches and its tail from the shared function.
A fault there breaks Webster's rebaseline as well as Weaver's re-entry.

## Rejected

- "A verify that fails after the added cards should get fresh fixers": the board entry asks for no such allowance, the change description states the choice, and the next re-entry gives one fixer.
- "An added card that edits a file a done card uses is refused as a dependency": `buildCardGraph` makes a card depend only on lower-numbered cards, so a card added after the begun ones never trips it.
- "The `DoneCards` count can misjudge a verify stop when cards are added and removed together": a plan that lost a done card is refused before the count, so a lower count always means an unbuilt card.
- "Weaver lacks Webster's `CheckBatchOrder`": the batcher contract orders the new batches, and the shared function checks the kept batches against the rest.
- "The amendment should be refused before a plan review": the entry asks for that only until the re-entry takes added cards, which it now does.
- "The needs-parent hash refresh has no test": a break there causes a false refusal, not wrong code or lost data, so the test-economy rule asks for none.
