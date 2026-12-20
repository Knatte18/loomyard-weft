```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the decision that asks for it, and each decision to the changes that build it.

**Decisions** (the board entry's `## Goal` points, plus the record's one `Added after Discussion` entry)
- G1: fold the tests that build a hub, pair or repository per subtest into a few ordered flows that build each once.
- G2: steps reuse one fixture, each resetting only the state it asserts on, and a failed step ends its flow.
- G3: keep every rule the deleted tests checked, as a row or a step.
- G4: change no production code beyond what a shared fixture needs.
- G5: if a fold sheds little, say so and land only what clearly cuts cost.
- G6 (Measure): the change description states processes, git calls and top-level tests before and after, using the farm tier2 baseline and one farm call on the tip.
- A1 (Added after Discussion, parent): one more after call on tip 6d32c9e82, and its figures are the after measure.

**Per change**
- C1: the 19 subtests of `TestHeddleCLI` become three flows: `RefusalsLockAndSyncOnAFreshHub`, `EntryOverrideAndImportVerbs` and `RendersAcrossWorktreesAndAnchors`. Traces to G1.
- C2: `flowStep` and `runFlow`, where the first failing step ends the flow. Traces to G2.
- C3: the resets inside steps and their helper, plus the doc change on `seedStore`. The resets are `removeAgentFiles`, `seedStore` reseeds, and the override setting switched off and its file removed. Traces to G2; the doc change is forced by C3's reuse of `seedStore` to replace a store.
- C4: the `agentFiles` var and `pairAnchor` const. Forced by C1/C5 (named constants).
- C5: `hubforge.AddPair` plus `hubforge.ReanchorPair` to `backend`, in place of the pair-carrying and `backend`-anchored templates. Traces to G1.
- C6 (commit 6d32c9e): `RenderChoosesAnExistingWorktree` compares the whole exclude file before and after. Traces to G3, forced by C5.
- C7: the file header comment. Forced by C1.
- Nothing traces to no decision, and no commit carries a `Pattern-Departure:` trailer.

**Per decision**
- G1: built by C1 and C5.
- G2: built by C2 and C3.
- G3: built in part, by C1 and C6. One rule is lost (finding 1).
- G4: built. The diff stat shows one test file changed and no production file.
- G5: does not apply; 283 to 159 processes is a clear cut.
- G6: built. `_lym/landing/summary.md` states 283/283/1 before and 159/159/1 after. `lym gate report` package_costs shows the tier 2 baseline at 283 and the latest at 159, measured on host septim, which is not this machine (Neve).
- A1: built. The call at 09:26:46 (id 1797755203865977819-951203) ran tier 2 on septim, after commit 6d32c9e at 09:25:51, and passed 4 of 4. Its 159 is the figure reported.

**Findings**

1. BLOCKING, scope. Location: `internal/heddlecli/cli_integration_test.go`, step `RenderSeedsAndWritesThePrime`, the exclude assertion (diff 002, lines 556–564).
   - Summary: G3 is not fully built. The exclude-seeding rule of the deleted `RenderSeedsAndWritesThePrime` subtest can no longer fail: its check is `strings.Contains(exclude, "/"+excluded+"\n")`, and the leftover `/backend/...` lines already contain each `/<name>\n` substring.
   - Why the lines are there: the pair at `backend` seeds anchor-prefixed lines in the shared exclude file. `fabriccore.WarpExcludeLines` writes `"/"+path.Join(anchorRel, listed)` (`internal/fabriccore/excludelines.go:119-125`), and `WithExcludeLines` appends each line with `"\n"` (`excludelines.go:72-88`).
   - Why they survive: `stripExcludeLines` drops only lines that trim to exactly `/<name>` (`cli_integration_test.go`, function `stripExcludeLines`). Commit 6d32c9e's message says these lines survive the strip.
   - Result: a render that seeds none of the prime's lines still passes. Under the old fresh prime-anchored hub, the same assertion could fail.
   - Fix: match whole lines (split the file and compare trimmed lines to `/<name>`), or assert the file gained exactly the prime's lines.

**Outside this lens:** `_lym/landing/summary.md` says "Both ran on the same Linux machine". The baseline record holds cpu figures from both neve and septim and names no one host, so that line is the handler's call.

I made no tool calls and created no throwaway repository.
