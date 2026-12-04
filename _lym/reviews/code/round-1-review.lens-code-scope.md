```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's Goal points and checked whether any Goal point has no change building it.

**Decisions.** These are the Goal points of the board entry. The record has no `Added after Discussion` entries.
- **G1:** find which packages the test projects' restore needs that the farm's package set leaves out.
- **G2:** make the package set the hub sends cover every project the tier builds, test projects included.
- **G3:** prove it with a tier2 `--host farm` run on lym-csharp that restores offline and passes.

**Changes and what they trace to.**
- **C1** (`internal/farmlisten/dependencies.go:124-127`, `:196-204`, `:277-294`): adds the `projectAssets.Targets` field, the loop over target library dependency ranges, and `minimumVersion`.
  - Traces to G2.
  - The G1 diagnosis appears in the commit message and in `_lym/landing/summary.md:8-14` (Microsoft.TestPlatform.ObjectModel 17.12.0 was left out). The diff itself has no separate G1 artifact, and G1 needs none.
- **C2** (`internal/farmlisten/dependencies_test.go:36-44`, `:76-82`): new assets `targets` fixture and expected rows. Forced by C1.
- **C3** (doc comments at `internal/farmlisten/dependencies.go:65-66`, `:117-118`, `:140`, and `internal/farmlisten/doc.go:61-62`): describe the new behaviour. Forced by C1.
- No change traces to no decision, and the commit carries no `Pattern-Departure:` trailer.

**Decisions and the changes that build them.**
- **G1:** C1. The diagnosis is carried by the commit message and the summary.
- **G2:** C1, with C2 and C3 following from it.
- **G3:** none.

## Findings

1. **MEDIUM · scope · `internal/farmlisten/dependencies.go:196` (the change as a whole)**
   - **Summary:** Goal point G3 is not built. No tier2 `--host farm` run on lym-csharp has restored offline and passed. `_lym/landing/summary.md:36-38` says the proof run "is not part of this change", and no `Added after Discussion` entry records a parent ruling that defers it.
   - **Evidence:** `_lym/discussion/decision-record.md:14` ("Prove it with a tier2 `--host farm` run on lym-csharp that restores offline and passes."). The record has no `Added after Discussion` section. `_lym/landing/summary.md:36-38`.
   - **Fix:** run the tier2 `--host farm` run on lym-csharp with the fixed binary and record the result in the change description. If the run cannot happen inside this task, leave the code in place and refer the deferral to the run's parent for a ruling.
   - **Out of lens, one line:** the lym-csharp assets files list project references with bare versions under project-type target libraries (for example `"LymCsharp.Units": "1.0.0"`). C1 would therefore name those projects as NuGet packages, and the G3 run would likely be refused. The code-correctness lens owns that.

I made no tool calls and created no throwaway repositories.
