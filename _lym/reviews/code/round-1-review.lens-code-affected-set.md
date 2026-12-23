```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff forces outside the lines it touches.

**List: per change, the set found**

1. **`languages.yaml` presets.** `preset_test.go`, `docs/python-hub.md` and `docs/typescript-hub.md` are covered. The Go, C# and Rust rows name no scribe skill, so nothing is forced there.
2. **`-comments` to `-code`, `-build` dropped.**
   - `git grep` outside `docs/research` and `testdata` finds full old names only in `reinterpret.go` and `ensure_integration_test.go`. Covered.
   - The descriptive form "the comment skill of the diff's language" is still in `loom-rubric-code-review.md:81`. **Not covered (finding 1).**
   - `docs/skills.md` and `docs/code-comment-conventions.md` are covered. The section names and the exceptions match the landed `code-quality`.
3. **New reinterpretation `language-scribe-code-skills`.**
   - The row in `configreg.go` is covered.
   - Marker, snapshot and first-write handling loop over the registry, so they need no edit.
   - The end-to-end registration is pinned by `TestEnsure_StaleWalk`. `TestModules_RowsRegisterTheirReinterpretation` lists only rows no walk test reads, so it needs no row.
   - The `doc.go` paragraph is covered. No doc lists reinterpretation ids.
   - The notice text and the first commit's message state something not yet true. **Finding 3.**
4. **Comment in `languageconfig/template.yaml`.** No other text quotes it.
5. **`agents.yaml` template, `discussion` gains `scribe:testing`.** No doc or test found lists that role's skills. Covered.
6. **Test-economy fragment.**
   - Eleven or more including stencils, the plan, code, discussion, harden and fix-check rubrics, `refusal-spec.md:44`, the lens sets, `budgetrecord.go:170` and `darn-fragment-bug-entry.md` all name the rule or the `## Test economy` heading. Both still exist, and "critical" is still defined there. Covered.
   - Stencil wording: each removed rule has a counterpart in the landed `testing` skill: broad tests, public surface, rows in one table, a new test only when none covers the area, single cases, expected values, and when a review reports a missing test. The rules the skill lacks are kept. No finding.
   - `PATTERN-test-speed.md` is updated.
   - `PATTERN-one-job-text` is not reconciled. **Finding 2.**
7. **Declared PATTERN changes.** My directive declares none, so there is nothing to check.
8. **Trailers.** No `Pattern-Departure:` trailer is on either commit; see finding 2.

**Findings**

1. **LOW, consistency, `contracts/stencils/loom/loom-rubric-code-review.md:81`**
   - Summary: the code-review rubric still sends reviewers to "the comment skill of the diff's language", a kind of skill this change retires. The rules now sit in `scribe:<language>-code`.
   - Evidence: `loom-rubric-code-review.md:81`. The new kind is named in `internal/languageconfig/template.yaml:1` ("code and testing skills").
   - Fix: say "the code skill of the diff's language".

2. **MEDIUM, consistency, `pattern/PATTERN-test-speed.md:433`** (severity for the handler to settle)
   - Summary: the diff states that the general test rule "stands in the `scribe:testing` skill", with lym's additions in the fragment. `PATTERN-one-job-text` says "A job's rules stand in one shipped text" and "A skill body never holds a job's rules". Neither that entry nor a `Pattern-Departure:` trailer accounts for the split.
   - Evidence: `pattern/PATTERN-test-speed.md:433-436`, the Rule section of `pattern/PATTERN-one-job-text.md`, and the messages of 9fa77c0f2 and 02023be6f.
   - For it: read literally this breaches a listed constraint, which the directive makes BLOCKING.
   - Against it: the board entry asks for exactly this cut, scribe is not a text lym ships, and the skill already held these rules, so the diff removes a duplicate. The entry's scans read only lym's shipped texts.
   - Fix: keep the cut, and explain it with a `Pattern-Departure: PATTERN-one-job-text` trailer on a new commit, or by a sentence in the entry on rules an outside skill owns.

3. **NIT, consistency, `internal/languageconfig/reinterpret.go:68`**
   - Summary: the notice mailed to every hub's orch says "as scribe no longer has build skills", and commit 9fa77c0f2 says scribe "has no <language>-build skill any more". Scribe still ships them, and removes them only once every machine runs this change.
   - Evidence: `reinterpret.go:68`. The board entry says scribe "leaves the old ones in place", and the installed scribe 1.1.0 lists `golang-build`, `python-build`, `csharp-build` and `typescript-build`.
   - Fix: word the notice as "which scribe is retiring". The commit message cannot be amended.

**Tool calls (3)**

- `git grep` for old skill names and descriptive forms: the inherited search was cut off at 80 lines by research files.
- `docs/skills.md`, the `one-instruction-per-job` study and its index entry, and `PATTERN-research-preamble`: only grep hits for these were in context. The study's outcome line, that the test-economy job landed as the fragment, still holds, so no finding.
- References to the reinterpretation ids, the phrase table in `jobtexts_test.go` and the lens tests: none of these were in context. The phrase table has no test-economy row in the part I read.

I created no throwaway repository.
