```yaml
lens: code-affected-set
outcome: reported
```

The fork's lens was code-affected-set: what the change to `contracts/stencils/burler/burler-review-format.md:41-44` forces outside the lines it touches.

**The set, per change**

The one change is the added bullet at `burler-review-format.md:41-44`. The `.` at the end of the earlier bullet's last line (`:40`) became `;`, so the list's punctuation still holds.

- **Embedding and rendering: covered.** `contracts/stencils/stencils.go:391` embeds the file. `internal/burlerengine/prompt.go:110` `renderReviewFormat` renders it unchanged for both halves, through `composeReviewPrompt` (`:174`) and `composeFixPrompt` (`:219`). The fixer template points at it through `burler-template-fixer.md:28`. None of these depends on the wording.
- **Tests: covered.** `internal/burlerengine/template_test.go:146-150`, the "review format" row, only checks that the template fills with its include. It asserts no wording, so nothing goes stale.
- **Parallel lists of facts to read before a fix: covered.** A grep of `contracts`, `internal`, `docs`, `pattern` and `PATTERN.md` for the list's wording finds it only in this file. No sibling stencil, such as `burler-step-fix.md` or `burler-fix-check-rubric.md`, keeps a copy that would need the same bullet.
- **The rule documents the bullet cites: covered.**
  - `pattern/PATTERN-lym-files.md:182-183` places the stand-in login file in the system temp directory, because the agent policy grants the temp root and tenter refuses a login file a grant reaches. That makes it "the `PATTERN` entry that places it".
  - `internal/tenting/agentpolicy/grants.yaml:140` grants `${lym_temp}`.
  - `internal/tenting/tenting.go:513-515` `emptyLoginFile` says the same.
  - None of these needs a change, and all of them back the bullet.
- **Stencil wording: covered.** No earlier rule in the list is dropped, weakened or contradicted. The bullets at `:35-40` are unchanged apart from the `;`.
- **Declared PATTERN changes: none declared, none needed.**
- **Commit 67b0384b6: covered.** It has no `Pattern-Departure:` trailer, and nothing differs from the answer key that would need one. The `Root-Cause:` line names the defect the diff removes: the list of facts named no check on where a moved file may lie.

**Findings**

None.

**Tool calls**

1. `internal/burlerengine/template_test.go:135-175`, plus a grep for the format's phrases and the stencil seed stamp. My context had only the test's line number, not what it asserts, and did not show whether other files repeat the list.
2. A grep for the list's exact phrases across `contracts`, `internal`, `docs`, `pattern` and `PATTERN.md`, and for login-file mentions in `PATTERN.md` and `docs/reference/claude-accounts.md`. I needed to confirm no sibling copy of the list exists.

I created no throwaway repositories.
