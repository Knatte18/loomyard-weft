---
round: 1
focus:
  - "The fixer's own call: does `lym gate test --gate code-burler-fix` run the comments lint with a base and changed-line set that match what the fix row's verify gate lints, both with and without --tier and package arguments? Follow the call path in the gate command, not only the template."
  - "The comment on AddCommentsLintToBurlerFix says an entry with no lints key takes the template's list at load: does the gate config loader really merge per field inside a `gates` entry, including when the hub file holds only part of the entry or no entry at all?"
  - "AddCommentsLintToBurlerFix against how the other gate reinterpretations are registered and run (file absent, local or per-worktree overlays, a hub list written through a YAML alias or null): is any hub shape that holds a tuned lints list left without the comments lint, and does a rerun leave an operator's later removal alone?"
  - "Scope against the task's goal: which other gate keys or fixer rows apply a comments lint at their verify gate but not in the writer's own call, and which prompts, help texts or docs still tell the fixer that this gate lints no comments or describe the code-burler-fix key without the lint?"
---

The diff is one commit with a `Root-Cause` line, so the round should also check that the stated cause is the one the code shows.
The decision record holds only the imported goal, so scope is judged against that text.
