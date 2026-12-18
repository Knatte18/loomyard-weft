```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** I listed every place outside the diff that reads, calls, asserts or describes what the diff changes, and checked whether each is left right.

**Change 1 — new fragment `loom-fragment-timed-host` (`contracts/stencils/loom/loom-fragment-timed-host.md`, `stencils.go`)**
- Registry entry: `stencils.go` +1210. Covered.
- Embed var and doc comment: `stencils.go` +275. Covered.
- Marker pin: `markers_test.go` +52. Covered.
- Shared-line allowance: `jobtexts_list_test.go`, darn pair lowered from 36 to 35. Covered, and lowering is the direction the list may move.
- Phrase table `jobPhraseRows` (`contracts/stencils/jobtexts_test.go:63-65`): **not covered**. Its doc line 64 and `pattern/PATTERN-one-job-text.md` under Enforcement both say: "The change that merges a job's copies into one text adds the job's row." This diff merges the darn pair's copies of the timed-host rule into one fragment, and no row was added. Finding F1.
- Gate behaviour the fragment quotes (the summary line reads `host local` or `host farm:&lt;machine&gt;`): matches `internal/gatecli/countersdoc.go:15`. Covered. Whether `host local` really means "no farm serves the package" is for the correctness lens.

**Change 2 — the two darn Step 4 lists include the fragment**
- Reader `makeChangeList` (`internal/darnengine/spec.go:242`) already reads with `stencilstore.ReadForEngine`, so the include is expanded. Covered.
- `makeChangeList` doc comment and the darn stencils' header comments: still accurate. Covered.
- Callers `internal/loomcli/darnwiring.go` and `internal/shuttleparity/seats.go`: their inputs are unchanged. Covered.
- Nesting depth: the darn lists are top level, the fragment includes nothing, so they are within `fragmentLevels`. Covered.

**Change 3 — the answerer stencil includes the fragment, and `AnswererPrompt` switches to `ReadForEngine`**
- Callers: `startAnswerer` (`answerer.go:236`) and `internal/shuttleparity/producers_test.go:410`. Both pass the engine. Covered.
- Rule in `pattern/PATTERN-stencil-ownership.md` (Engine blocks: a producer that fills a stencil with no include map reads it through `ReadForEngine`): now followed. Covered.
- The stencil's header comment gained an include line. Covered.
- Test: `TestModule_AnswersAQuestionAtEveryLevel` (`answerer_test.go:84`) renders the real stencil and asserts an answerer starts. An unexpanded include would fail `stencil.Fill`, so the path is exercised. Covered.
- Package doc `internal/autonomyengine/doc.go:39-55` does not describe how the stencil is read. Nothing left stale.
- `relayAnswer` still reads `autonomy-reply-answerer` with plain `Read`. That stencil has no include, so it is unaffected.

**Change 4 — the orch role (`contracts/orchrole/role-run-calls.md:105-107`) restates the rule**
- Rule in `pattern/PATTERN-one-job-text.md`: when the orch needs a job's rules too, the text is a deployed spec under `contracts/specs` with a `specverb` verb, and every other text names it "and restates none of them". **Not covered.** The rule went into a stencil-only fragment and the orch got its own wording. The fallback sentence (a summary line reading `host local` means no farm serves the package) is missing from the orch's copy, so the two have already drifted. Finding F2.
- `orchrole.go`: embedded bytes with no include support, which confirms the orch cannot include the fragment. That is the case the PATTERN sends to a spec plus verb.
- `jobtexts` repeated-line scan: the orch's wording shares no line word for word with the fragment, so the scan passes. The pattern's Bound says review holds such retold rules.

**Commit messages and departures:** the range has one commit, `5e6448f4`. It carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed for a loosened check (the list change lowers a cap). The one-job-text departure in Change 4 has no `Pattern-Departure:` trailer to excuse it.

**Declared PATTERN changes:** the directive declares none, so nothing to check.

**Findings**

1. **F1** — severity BLOCKING; class design; location `contracts/stencils/jobtexts_test.go:65`
   - Summary: the timed-host fragment merges the darn pair's copies of the rule into one text but adds no `jobPhraseRows` row. PATTERN-one-job-text's enforcement requires the merging change to add one.
   - Evidence: `contracts/stencils/jobtexts_test.go:63-64`, and `pattern/PATTERN-one-job-text.md`, Enforcement, third bullet ("The change that merges a job's copies into one text adds the job's row").
   - Fix: add a row whose job is the timed-call host rule, owned by `loom-fragment-timed-host`, with phrases only that rule uses.

2. **F2** — severity BLOCKING; class design; location `contracts/orchrole/role-run-calls.md:105-107`
   - Summary: the orch needs the timed-host rule, so PATTERN-one-job-text requires it to be a deployed spec under `contracts/specs` with a `specverb` verb that the orch, the answerer and the darn lists name. Instead the orch restates the rule in its own words, and its copy already lacks the fragment's fallback sentence.
   - Evidence: `pattern/PATTERN-one-job-text.md`, Rule, bullets 1–2; `contracts/orchrole/orchrole.go:1-7` (embedded, no includes); `contracts/stencils/loom/loom-fragment-timed-host.md:7-9` against `role-run-calls.md:105-107`.

Tool calls:
1. Grep of `internal/autonomyengine/doc.go` for the answerer, `stencils.go:1400-1420`, and `jobtexts_test.go` for `jobPhraseRows` and the old host wording. The manifest held neither the package doc's answerer wording nor the phrase table.

I created no throwaway repositories.
