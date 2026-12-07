```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set against its surroundings.

**Findings**

1. **MEDIUM**: `_lym/landing/summary.md`, the change description, was not updated for the F1–F4 behaviour changes and now disagrees with the code.
   - The inline-flag list `(-c, -e, -ne, -r, --eval, --print)` omits `-E` (and `-p`). The code has `[cerpE]` in `interpreter.go`.
   - The open modes are given as "a quoted `w`, `a` or `x` mode". The pattern now also matches `r+`.
   - Nothing says that `ruby -i` is now refused. It is a new in-place refusal in both the shell-edit and read-only-write rows, has its own `Forms` entry, and changes the steer text. The opening line and "The row's steer and notice now name the route" are silent on it.
   - "Blast radius: shellguard" and the "What changes" list also omit the edit-directive stencils and the `docs/overview.md` edits. The stencils change what every spawned role is told.
   - The false-deny bullet says "a write call in a later command after an inline script". The corrected comments say any argument word ending in c, e, r, p or E triggers it, even on a script-file run.
   - If the description is edited, `lym loom validate-description` must be run afterwards.

No other stale twins in live code or docs. The remaining hits for the old refusal wording are dated records under `docs/research`.

Tool calls (1 of 6):
- One Bash call: grep for twins of the in-place and refusal wording, plus `_lym/landing/summary.md`. My context held neither.

I created no throwaway repositories.
