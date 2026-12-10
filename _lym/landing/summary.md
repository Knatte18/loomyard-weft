# Render heddle into one Bolt file per target, HEDDLE.md an index

`HEDDLE.md` at the Bolt checkout's root rendered every heddle entry of every target in one file:
agent-file rules, session-prompt passages, board-policy rules and Claude settings side by side,
so a reader looking for one kind had to pick it out of the others.
Heddle now renders one file per thing a reader looks for, and `HEDDLE.md` becomes the index of those files.

The files beside `heddle.json`:

- `AGENT-FILES.md`: what a worktree's `CLAUDE.local.md` and `AGENTS.override.md` receive.
- `SESSION-PROMPTS.md`: what lym appends to the prompt of every Claude and Codex session.
- `ORCH.md`: what an orch session reads at its launch, unchanged except that it now points to `SESSION-PROMPTS.md` instead of `HEDDLE.md`.
- `BOARD-POLICY.md`: the `board-policy` skill as a worktree receives it, lym's policy then the hub's rules, in a fenced block.
- `CLAUDE-SETTINGS.md`: what heddle merges into a worktree's `.claude/settings.local.json`.
- `HEDDLE.md`: a section per file above, listing each entry that feeds it with its order, source, slug, where it lands and what it does.
  A file no entry reaches says so.

## Design

- `internal/heddleengine/targetviews.go` holds `targetViews`, one row per file with the targets it shows,
  and `BoltFiles`, the one list of every file heddle renders there, `HEDDLE.md` first.
  Every writer renders from that list: the `lym heddle set` and `remove` save path, heddle's Bolt replayer,
  and the hub config reconcile, which also snapshots and restores each listed file on failure.
  The replayer's `Claims` matches the same list, so adding a file is one row of `targetViews`.
- Each non-shared target is shown by exactly one file.
  An entry aimed at a shared target (`agents-file`, `agents-prompt`) shows under the targets it renders into.
  An entry reaching the targets of several files has a row in each file's section of the index.
- The index and the new files leave the operator layer out through the new `readBoltLayers`;
  `ORCH.md` leaves it out as before, reading its layers itself.
- The agents.yaml derived-entry warning shows only in `CLAUDE-SETTINGS.md` and the index; the override warning shows in every file.
- The `claude-prompt` and `codex-prompt` target names become constants in `target.go`, so the views can name them.

## To check by hand

- Run `lym heddle set` or a Bolt replay against a real hub's Bolt checkout and read the new files and the index, since tests render them only from fixture stores.
- After the first render, the board sync commits the four new files; confirm that commit lands and pushes cleanly.

## Merge danger

**Door:** one-way
**Blast radius:** heddle

The board sync commits and pushes the new files to each hub's Bolt remote.
A revert leaves them there, stale and no longer claimed by the replayer, until removed by hand.
