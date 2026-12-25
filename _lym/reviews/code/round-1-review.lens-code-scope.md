```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the decision that asks for it (lens code-scope).

**Decisions** (decision record alone; it has no `Added after Discussion` entries)

- G1, from the record's "What to do": "Consider one line in the file-editing directive: end an Edit's `old_string` and `new_string` on a non-space token." Built by change C1.

The record's "What happened" and "Why it is abnormal" sections are background and ask for no change of their own.

**Changes**

- **C1:** one added line at `contracts/stencils/engine/claude/edit-directive.md:12`.
  - It traces to G1. It is one line, in the file-editing directive, and covers both `old_string` and `new_string`.
  - "end both on the token that follows" matches the record's reported remedy, strings that "end on the following token".
  - The stated reason, that Edit can drop the space and still report success, comes from the record's own account.
  - Leaving the Codex copy alone is within scope. The record places the fault in the harness's Edit tool, the entry's `touches` lists only the Claude copy, and the Codex copy edits with `apply_patch`.
- **C2:** one added line at `internal/editdirective/doc.go:31`.
  - Forced by C1. The line above it says "each copy carries every rule above", and a rule in the Claude copy alone needs that invariant qualified.
- **C3:** one added line at `pattern/PATTERN-stencil-ownership.md:106`.
  - Forced by C1. Line 105 says each copy "carries every rule in its engine's tool wording", which C1 alone would make false.

No change traces to nothing, and no decision is left unbuilt. The commit has no `Pattern-Departure:` trailer, and none is needed for scope.

**Findings:** none.

**Tool calls:** none; the inherited context held everything the procedure needed. I created no throwaway repository.
