# Render the orch whole system prompt into a file in Bolt

`orch-prompt-in-bolt` · Task · enhancement, orch, heddle · starting · Worktree-Create

## What was seen

The orch's system prompt is assembled from the shipped orch role under `contracts/orchrole/`, the shipped glossary,
and every heddle entry aimed at the `orch-prompt` target (`internal/orchengine/prompt.go`).
The operator can read the heddle entries in Bolt's `HEDDLE.md`,
but no file shows the whole prompt an orch session gets, and finding the role means hunting for `orch-role.md` in lym's source.

## The change (operator, 2026-12-09)

- lym renders the orch's whole system prompt, as an orch session of the hub would get it, into one file in the Bolt checkout,
  beside `HEDDLE.md`, such as `ORCH.md`.
- It holds the role, the glossary and every `orch-prompt` heddle entry, in the order the orch gets them,
  with a heading naming the source of each part,
  and a list of the side files (`role-*.md`) the role points to, each with the event that makes the orch read it.
- lym renders it again whenever one of its sources changes: at every heddle render, and when a new lym is installed.
  Bolt's sync commits it as it commits `HEDDLE.md`.
- The file is for reading only; a header says how each part is changed:
  `lym heddle set` for heddle entries, a task on lym for the role.
