---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/arm.go:246
    summary: verbReadsOnlyRunRecords adds a third copy of the verb-name literal "validate-description" where PATTERN-code-conventions asks for one named constant, so a rename of the verb silently drops it back to the strict resolver
    fix: "In internal/loomcli/validate.go (package loomcli) declare one unexported constant for the verb name, for example `validateDescriptionVerb = \"validate-description\"`, with a one-line doc comment. Use it for the `Use:` field of validateDescriptionCmd (validate.go:104), in the verb list of the `case` at internal/loomcli/cli.go:380, and in verbReadsOnlyRunRecords at internal/loomcli/arm.go:246. In internal/loomcli/wiringfamily_pairhub_test.go (also package loomcli) pass the constant to both `arm` calls and the `t.Fatalf` text of wiringArmWorktreeFileVerbs in place of the literal."
---

### [BLOCKING] The validate-description verb name is a repeated literal

**Location:** `internal/loomcli/arm.go:246`

**Issue:** `PATTERN-code-conventions` (Named constants) asks for one named constant for a name that can go stale, declared once and used everywhere, never a repeated literal.
The diff adds `name == "validate-description"` to `verbReadsOnlyRunRecords`, next to `shuttleengine.OutputPathsVerb` in the same expression.
The same name already sits as a literal at `internal/loomcli/validate.go:104` (`Use:`) and `internal/loomcli/cli.go:380`.
If the cobra verb is renamed, `cwdResolver` stops matching it and falls back to `lymcwd.Resolve`, which brings back the subfolder refusal this task fixes, and no build or test notices.
The rule is a listed constraint, so the violation is BLOCKING.

## Rejected

- Reroute-cap halt keeps the producer's reason on one line (lens:code-correctness, LOW, `internal/shedengine/reroute.go:71-75`): that reason is lym's own composed halt line, a cap message that quotes the producer's reason and ends with a way forward. It is not the agent's report handed back whole. The board entry asks for the line breaks only where the halt reason is the agent's own report, and it names lym's own reasons as one line already. The Halt-Stuck arm that the diff changes is the path the entry describes.

Holistic notes from the handler, with no finding raised:

- `fenceFor` makes the fence one backtick longer than the longest backtick run anywhere in the reason. No line of the reason can then equal the fence, so `cutReason` closes at the right line. `Parse(Render(n))` round-trips the new `haltnote_test.go` row, whose reason holds its own yaml fence and a `producer:` line. A pre-change note with a three-backtick fence and a one-line reason still parses: the unchanged golden and the older-note rows pin this.
- A one-line reason with no backtick run of three or more renders byte for byte as before, since `HaltReport` is `strings.TrimSpace` of the same text that `oneLine` trims. A one-line reason that holds a run of three backticks now gets a longer fence. The fix needs that change, so it is no regression.
- `stuckReason` in shedengine is where the newlines are lost, and the diff fixes it there while the status file keeps the one-line form, as the board entry asks.
- `ResolveInside` accepts every directory of the worktree and its records sibling. `validate-description` therefore no longer refuses inside the worktree, and the board entry's conditional refusal wording needs no change. The wiring test arms the verb from `nested/deeper` and pins the description path.
- The change description's claims, its two `Root-Cause:` trailers and its `one-way` door, with blast radius `loom`, match the diff: the note format changes in a way an older parser misreads.
