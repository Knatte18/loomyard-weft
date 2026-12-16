```yaml
lens: code-affected-set
outcome: reported
```

Task: review lens code-affected-set. For each change, I listed what reads or asserts it and checked whether the diff leaves any of it wrong.

**What each change reaches, and whether it is covered**

1. **`contracts/stencils/loom/loom-rubric-code-review.md`, "Comment-convention compliance" bullet**: the old rule is replaced by "follows scribe".
   - **Brief rubric** (`contracts/stencils/loom/loom-rubric-code-review-brief.md:25`): it repeats the dimension name only, and the name is unchanged. Covered.
   - **Other stencils, specs, docs, `PATTERN.md` and `pattern/`**: a search found no second copy of the old rule ("repository's own conventions/standard", "surrounding code already follows"). `docs/code-comment-conventions.md:5` already points to `scribe:code-quality` as the operative rule. `contracts/specs/loom-plan-spec.md:404` and `docs/overview.md:2892` name only the rationale doc. Covered.
   - **Skills the reviewer session receives**: the rubric now holds the reviewer to `scribe:code-quality` and the language's comment skill.
     - `internal/agentconfig/template.yaml:12` gives `burler` `scribe:code-quality`.
     - `internal/languageconfig/template.yaml:1` adds the language's comment skill to "the Burler seats of a code round".
     - Both skills the text names reach the reviewer. Covered.
   - **Rule that no stencil asks an agent to load a skill** (`contracts/stencils/roleskills_test.go:1-4`): the new sentence names `scribe:code-quality` as a pointer, with no load verb, so it does not match. Covered.
   - **Tests asserting the removed sentence**: no test asserts "own standard" or "not loomyard". Covered.
   - **Commit 61c738f88 `Root-Cause:` trailer**: it names the bullet's old standard, which is the defect the diff removes. There is no `Pattern-Departure:` trailer, and the directive declares no PATTERN changes. Covered.
2. **`contracts/stencils/rubric_test.go`, new `commentSkill` column and assertion**: checked against the repository's test rules. **Not covered**, see F1.

**Findings**

- **F1 — BLOCKING, design.** Location: `contracts/stencils/rubric_test.go:51-52, 56, 108-110`, plus the header line 4 and the doc-comment bullet at line 39.
  - Summary: the new `commentSkill` assertion pins a stencil's static prose. It checks that the rendered rubric contains "`scribe:code-quality`", a literal in the rubric's wording.
  - No Go code fills, reads or names that value inside the stencil; a search of non-test Go under `internal`, `cmd` and `contracts` found none. So it is not one of the things a stencil test may pin.
  - Evidence: `pattern/PATTERN-test-speed.md:348-352` says no test pins a stencil's static prose. The only pins it allows are a marker set, a Fill round-trip, a Go-filled marker's position, a value Go fills, reads or names, a fragment Go chooses, or a rule across a stencil family. The rubric's own "Test economy" list makes this a finding too: "a new assertion on the static prose of a stencil".
  - Fix: remove the `commentSkill` field, its row values, the assertion, the header line 4 and the doc-comment bullet at line 39. Review guards the wording.

Tool calls:
1. grep over `contracts`, `docs`, `internal`, `PATTERN.md`, `pattern/` and `CLAUDE.md` for other copies of the old rule wording: the handler's grep covered only `contracts/` and `docs/`.
2. grep of test files for assertions on the removed sentence or the dimension name: the manifest held no test search.
3. Read of `contracts/stencils/roleskills_test.go` lines 1-40: to check the new skill pointer against the rule that no stencil asks an agent to load a skill, which the manifest lacked.
4. grep of yaml, Go and md for where reviewer roles get `code-quality` and the comment skills: needed to confirm the skills the rubric names reach the reviewer; not in the manifest.

I created no throwaway repository.
