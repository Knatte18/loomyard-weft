```yaml
lens: code-affected-set
outcome: reported
```

Task: the `code-affected-set` lens, covering what the three added lines force elsewhere.

**Affected set per change**

1. **`contracts/stencils/engine/claude/edit-directive.md:12`, the new rule in the rendered Claude directive**
   - Renderer `internal/editdirective/editdirective.go`: covered. It reads the file at call time, and the line adds no marker.
   - Prompt producers that carry the copy (seat, loom driver, gatefixer, arbiter, dobby, weaver, landing, friction, sampler and others): covered. They take the whole text.
   - `internal/editdirective/editdirective_test.go`: covered. It asserts "Edit or Write", no `{{`, no banner and no trailing newline, and all still hold.
   - `contracts/stencils/govalues_test.go:57-58`: covered. It asserts only the output-paths command in both copies.
   - `contracts/stencils/jobtexts_test.go:70-82`: covered. The edit directive copies own the edit rule, and my search found no other shipped text that states the new rule.
   - `contracts/stencils/engineterms_test.go`: covered. The tool names stand inside the Claude engine directory.
   - `internal/shuttleparity`, with PATTERN-engine-parity: covered. It compares the directive by channel and key, and the background states that differing text is outside the comparison.
   - `internal/testkit/stencilkit` and `internal/shedrecipe/fixture_test.go:567`: covered. The first reads the copy from the directory, and the second writes its own stub.
   - Codex copy: covered. It edits with `apply_patch`, and the changed invariant text allows the difference.
   - Other Claude text on Edit, `contracts/stencils/engine/claude/absolute-paths.md:6`: covered. It speaks only of paths.
   - Stencil wording: no existing rule is dropped, weakened or contradicted.

2. **`internal/editdirective/doc.go:31`, the exception to "each copy carries every rule above"**
   - `pattern/PATTERN-stencil-ownership.md:104-106`: covered, changed in the same diff.
   - `internal/editdirective/doc.go`, "What it says": covered. The new rule is not listed there, so "every rule above" stays true.

3. **`pattern/PATTERN-stencil-ownership.md:106`, the same exception in the rule background**
   - `PATTERN.md` index entry: covered. It does not state that the copies are equal.
   - Same file, "Engine blocks" section, "A Codex copy says what the Claude copy says in Codex's terms": **not covered**, see finding 1.
   - `pattern/PATTERN-one-job-text.md` ("each says in Codex's terms what another engine's copy says") and the comment at `contracts/stencils/jobtexts_test.go:42-43`: covered. Both give the reason the repeated-line scan skips Codex blocks, and that reason still holds.

**Declared PATTERN changes:** the directive declares none, so there is nothing to check.
**Commit messages:** one commit with no `Pattern-Departure:` trailer, and none is needed.

**Findings**

1. **LOW, `consistency`, `pattern/PATTERN-stencil-ownership.md:106`**
   - Summary: the new exception is stated only under "Edit directive", while the "Engine blocks" section of the same file still says without exception that "A Codex copy says what the Claude copy says in Codex's terms".
   - Effect: the edit directive is an engine block, so the two statements now disagree. Someone following the general one would add the Claude-only rule to the Codex copy.
   - Fix: let the general bullet admit the exception, for example by stating it there once and dropping it from the lower section.
   - Evidence: the "Engine blocks" bullet that opens "A Codex copy says", against lines 104-106 of that file; `contracts/stencils/engine/claude/edit-directive.md:12`, which has no counterpart in `contracts/stencils/engine/codex/edit-directive.md`.

**Tool calls**
- Search for the edit-rule phrases and for other text about the Edit tool: my context lacked any other stencil, skill or Go text that tells an agent how to use Edit. The phrase list itself did not match.
- Search for statements that the engine copies are equal, and for Go readers of the directive: my context held file names only, not the lines.

I created no throwaway repository.
