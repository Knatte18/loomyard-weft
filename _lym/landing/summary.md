# Cut the shipped heddle texts and orch role texts to their rules

The instruction texts shipped in the binary are rewritten by the prose cut test:
a sentence that can go without changing what an agent must do is gone,
and each rule is stated once, with no background, examples or restatement.
No rule is added, dropped or changed in what it requires.

## What changed

- `internal/heddleengine/shipped.json`: the agents-file entries.
  The shell-directory entry is now the one rule, never `cd`, with its ways to reach another directory.
  The notebook entry keeps its three rules without their reasons.
  The edit-round entry drops its closing line, which restated its numbered steps.
- `internal/heddleengine/glossary-core.md`: the preamble is cut to its rules; the terms are unchanged.
- `internal/heddleengine/board-policy.md`: the background behind rules is cut,
  such as why a body is rewritten whole, why Discussion rounds stay, and what Drift-Baseline does with a recorded scope.
  Two overlapping note rules are merged into one.
- `contracts/orchrole/orch-role.md`: background clauses, such as what a command or a row does behind the scenes, are cut.
  The `cd` rule is removed, since the worktree instructions every session gets already state it.
  The knock-off definition is removed, since the core glossary in the same prompt defines it.
  Notice bullets that repeated an on-demand file's pointer now only name the notice.
- `contracts/orchrole/role-*.md`:
  - The rule for a task whose scope closed at Code-Review was stated in four places.
    It is now one section, A closed scope, in `role-run-calls.md`,
    and `role-code-review.md` and `role-landing-halts.md` point to it.
  - `role-findings.md` no longer repeats the intake rules, which `role-intake.md` holds.
  - `role-triage.md` no longer repeats the release go-ahead, which the board policy holds.
  - `role-row-reached.md` no longer repeats the closing line every message to an agent carries, which the role states.
  - `role-slack.md` no longer repeats the role's rule that a status line stays in the pane.
  - `role-record-review.md` drops its YAML example, since the format sentence above it already gives every field.

The wording the tests pin stays:
the entry headings, the message tail in the role, the side-file bullets and the line for a request mail no pointer names.

## Design decisions

- `internal/heddleengine/glossary.md`, the full glossary, is left as it stands.
  It renders into no prompt and is printed on demand, one term per line.
- `internal/heddleengine/placement-rules.md` is left as it stands: it is a maintainer's document and is not embedded.
- The intake rule kept is the stricter of the two that stood: `start` is the only `lym board intake` verb the orch runs.
- The orch role's broader go-ahead rule stays beside the board policy's narrower one,
  since it covers every step that starts work, not only merge, promote and release.

## Merge danger

**Door:** two-way
**Blast radius:** orch
