```yaml
lens: code-scope
outcome: reported
```

I reviewed the diff (commit 244b85d20) against the Goal in `_lym/discussion/decision-record.md`, under the code-scope lens.

**Decisions (goal points of the Goal; the record has no `Added after Discussion` entries)**
- G1: Amend PATTERN-lym-files to admit a worktree's state that a confined session must not reach, kept under the per-user lym state directory in a named lymdirs directory (decision-record.md:12-13).
- G2: Update PATTERN.md's entry line (decision-record.md:14).
- G3: Update the Durable and ephemeral state rule (decision-record.md:14).
- G4: Update the Machine-wide state rule (decision-record.md:14).
- G5: Drop the departure once the rule covers it (decision-record.md:15).

**Changes → decision**
- C1: PATTERN.md entry line (PATTERN.md:20) and the background summary line (pattern/PATTERN-lym-files.md:3) add "a worktree's state a confined session must not reach". Traces to G2 and G1. The summary line is forced by C1, since the two lines must match word for word.
- C2: The Durable and ephemeral state rule line (:7) and the new bullet (:53-57). Traces to G3 and G1.
- C3: The new sentence "The last two bullets below name the exceptions." (:12). C2 forces it, because the rule now has two exceptions.
- C4: The Machine-wide state rule line (:66) and the new paragraph (:71-72). Traces to G4 and G1.
- C5: The new general bullet "A directory of a worktree's state holds one directory per anchor…" (:84-87). It sets a layout contract: `standalonestate.Hash8` naming, a guarded path refused a write grant, and deletion at teardown. G1 and G4 ask only for placement under the per-user state directory in a named lymdirs directory. This traces only in part, see F1.
- C6: The reed launch directory bullet is reworded as a case of the rule (:88-89). Traces to G5.

**Decision → changes**
- G1: C1, C2, C4 (C5 in part)
- G2: C1
- G3: C2, C3
- G4: C4, C5
- G5: C6. No other departure record exists in the repository to drop. The `Pattern-Departure` trailer sits in commit 282bc4fe3, which is already in history. Commit 244b85d20's message and `_lym/landing/summary.md:24-26` both record that the departure is dropped in the docs only. G5 is built as far as the diff can build it.

**Findings**

- **F1**
  - Severity: LOW
  - Class: scope
  - Location: pattern/PATTERN-lym-files.md:84-87
  - Summary: The new general bullet adds layout obligations the Goal does not ask for. These are per-anchor `Hash8` naming, membership in the guarded paths a confined session's start refuses a write grant to, and deletion at the worktree's teardown. G1 and G4 ask only for placement under the per-user lym state directory in a named lymdirs directory. A trimmed bullet would state that placement and leave the reed-specific layout in the reed bullet. (Whether the bullet matches the code is another lens's question.)
  - Evidence: decision-record.md:12-13; pattern/PATTERN-lym-files.md:84-87

No other scope findings.

Tool calls:
1. grep of the repository for "departure" files and for `reed-launch`/`ReedLaunch` in docs. My context lacked any search for a departure ledger, or a doc beyond the pattern file, that G5 might require the diff to change.

I created no throwaway repositories.
