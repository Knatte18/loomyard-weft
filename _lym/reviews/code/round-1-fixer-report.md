---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Applied the proposed text but dropped its closing \"and report it\": the resume row it cites reads plain orch at full (ActionResume, reports false), so the clause added a duty the table does not give. The adopt itself is reported through its own row."
  - id: F6
    disposition: fixed-differently
    reason: "The proposal said the note becomes a draft project, but the draft status applies to tasks alone (internal/boardengine/doc.go:291-292). The line now says the note gets the project, made with lym board upsert and \"kind\":\"project\", or profile wide, and is reported. The triage role file's unlevelled rule forbidding a project or profile wide from a triage line (contracts/orchrole/role-triage.md) was levelled to match."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "Inserted the proposed entry, and also dropped the \"and\" before `lym beam status`, which would otherwise sit mid-list ahead of the new entry."
  - id: F11
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- **F1, F2, F10, F11** (`f228396e0`), `internal/stopclass/actions.go`, `internal/stopclass/stopclass_test.go`, `docs/overview.md`:
  - The capacity row reads `orch` at `halts`, and its text drops "or a gate tier's farm".
    Since the row reports, its `halts` cell renders `orch, reports`.
  - The profile-or-project row names `beam.autonomy` alone and stays `operator` at every level.
    A new row, `ActionProfileTriageKeys`, follows it in `actionOrder`: it covers a profile or project whose chain sets a triage key and reads operator, operator, orch with reports.
  - The adopt row and its constant's doc comment exclude `--take-hold`.
  - `TestDecide_ActionRows` pins the new row and the changed capacity row, and the overview's autonomy-table block is re-rendered to match.
  - The overview's beam entry names `lym beam autonomy`.
  - Red-check: setting the capacity row's `halts` cell back to `operator` and the new row's `full` cell to `operator` failed `TestDecide_ActionRows/set-capacity` (`Decide(set-capacity, halts, true) = operator; want orch`) and `TestDecide_ActionRows/profile-triage-keys` (`Decide(profile-triage-keys, full, true) = operator; want orch`). Both were restored and `git status` was clean.
- **F3** (`e1ef7b1ce`): the `lym board queue` help and the `MoveInQueue` refusal both use the levelled wording.
  No test asserted the old refusal text.
- **F4** (`5322bc320`): the help of `lym beam autonomy` says it runs from the prime or a beam.
  `_lym/landing/summary.md` says the same, and its rows list now matches F1, F2 and F11.
  `lym loom validate-description` passes.
- **F5** (`5b66a2c08`, `68bddf99a`): the orch role keeps the runs an adopt took over paused.
  At `full`, after an adopt the orch decided, they stay paused until the adopt's check is green, then resume as the resume row gives (fixed differently, see frontmatter).
- **F6** (`6a1df1fe5`, `e53b1ee23`): the module's triage instruction gives a note the project or profile `wide` it needs and reports it.
  The triage role file's "What stays a note" rules are levelled to match (fixed differently, see frontmatter).
- **F7** (`3b348bdde`): the board skill names the orch where the table gives it the call.
- **F8** (`49133394a`): the glossary's intake entry is levelled.
- **F9** (`61a9fcada`): the orchengine package doc says the orch reads its level and the table through `lym beam autonomy`.

The gate passed on tier0 for the changed packages (stopclass, beamcli, boardengine, boardcli, orchengine, heddleengine, contracts/stencils and contracts/orchrole), and again for the role packages after the self-check fixes.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM: the F6 stencil line contradicted `contracts/orchrole/role-triage.md`'s unlevelled ban on a project or profile `wide` from a triage line. Fixed: the role file now allows them when the module's instruction says so, which it does only at `full` (`e53b1ee23`).
- fix-proposal, MEDIUM: the same finding as the consistency lens's, merged with it and fixed by the same change.
- fix-proposal, LOW: the capacity row's `halts` cell renders `orch, reports`, and the per-worktree key row reads plain `orch` for the same keys. Disputed, on the ground that every fix is worse:
  - `rowNames.cell` (`internal/stopclass/actions.go`) marks every orch cell of a reporting row, so the mark cannot be dropped at `halts` alone.
  - Dropping `reports` loses the report at `full` that the change description promises for capacity keys.
  - Removing the row puts the keys back under the per-worktree key row, which the operator's complaint about capacity keys at full asked to separate.
  - The extra report at `halts` only tells the operator more and takes no step from the orch.
- fix-proposal, LOW: F5's "and report it" added a duty the resume row does not give. Fixed: the clause is dropped (`68bddf99a`).

## Disputed

None of the review's findings.
One self-check finding was disputed; see Self-check.

## Deferred

None.

## Rulings

None.
F12 is a `decision`-class finding left to the parent.
