# Card 17 — pattern-cli-cobra

**Edit:**
- `PATTERN.md`
- `pattern/PATTERN-cli-cobra.md`

**Intent:** Carry the declared change to `PATTERN-cli-cobra`: `cmd/lymfarm` is the one program besides `lym`, and it mounts no cobra subtree under `cmd/lym/main.go` (Constraints).
Replace the entry's overview line in `PATTERN.md` with exactly this line:

```markdown
- `PATTERN-cli-cobra` — Adding or wiring a CLI module: a cobra subtree under one root in `cmd/lym/main.go`; standalone wiring only through `internal/cliwire`; the farm server `cmd/lymfarm` (new) is the one other program. (test) — [background](pattern/PATTERN-cli-cobra.md)
```

The background file's opening line takes the same rule text, and its `## Cobra subtree` section gains a short paragraph:
`cmd/lymfarm` is the farm server's own program, parses its own flags and mounts no cobra tree, so `newRoot`'s checks do not walk it and `cmd/lym/registration_test.go` names no package of it.
The rule's text is review-held for the program set; no test changes.

**ImpactSummary:** One PATTERN entry line and its background change wording; no code or test reads them.
