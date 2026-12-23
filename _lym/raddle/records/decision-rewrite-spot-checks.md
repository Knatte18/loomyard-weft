## Goal

lym rewrite: spot checks of an area, redo, and taking in the parent's changes

Takes: Settled blocks and their commits, the restore of paths and the trailer read from rewrite-settle, and the transcript checks of rewrite-worker-checks.
D4's checker is a fresh subagent of the coordinator that reads a sample and edits nothing; its default model is `opus[medium]`.
Delivers: D12: `checklist --add` with the checklist in every later worker and checker prompt, `redo --pilot`, the pilot's figures and the projection in `status`, and the refusals of `sample` and `verdict` without a valid approval. The rest stands since rewrite-divide, and the carried D1, D5, D12 flow holds as it does there.
D13: whole, with the checker stencil and the printed Agent call per checker. `verdict` applies D8's checks to the checkers' transcripts. An area with a dirty file that no worker explains cannot close, as D10 says, and an area that closes has its state committed to the records branch, as D15 says.
D16: `refresh`, with the fabric merge that stops before its commit. The spec's order of steps and the text in `docs/overview.md` come in rewrite-file-finish.
The read that decides whether a block is settled counts the reopening commits of `redo`, `verdict`, `reopen` and `refresh`.
The new merge is a function of its own, so `lym fabric merge-in` and its callers stay as they are.
Exports: The merge that stops before its commit in `internal/fabricengine`, called by `refresh` in `internal/rewriteengine` here.
The verbs `checklist`, `sample`, `verdict`, `redo` and `refresh`, called by the coordinator.

## Scope

The part changes these packages:

- internal/fabriccore (about 90 changed lines)
- internal/fabricengine (about 260 changed lines)
- internal/rewritecore (about 380 changed lines)
- internal/rewriteengine (about 800 changed lines)
- internal/rewritecli (about 190 changed lines)
- contracts/stencils (about 90 changed lines)

## Decisions

### D12 — The pilot comes first, and the operator's approval opens the rest

**Decision:** `lym rewrite divide` makes the areas, and `divide --pilot` then marks three blocks of each kind in use, spread over the tree.
Pilot blocks belong to their areas like any other block.
The coordinator starts their workers itself, they settle as usual, and it goes through the diff with the operator.
What the operator objects to becomes lines the coordinator adds with `lym rewrite checklist --add`;
every later worker and checker prompt carries the checklist.
`redo --pilot` puts the pilot blocks' files back to their base and runs the pilot again, on other models if the operator has changed them,
until the operator is satisfied.

`status` shows the pilot's peak contexts, rejections and tokens per kind, and the number of workers and tokens they project for the whole rewrite.

`lym rewrite approve` records the operator's approval and the settings it covers.
Without a valid approval `lead`, `sample`, `verdict` and `finish` refuse, and `next` hands out pilot blocks only.
An approval lapses when a kind's model, effort or skills, the 5-line limit, the `doc_large` size or an include or exclude pattern changes.
It also lapses when a sampling share, the least number of blocks in a sample or the error limit changes.
`reopen --agent` changes one stuck block on the operator's word and lapses nothing.

**Bound:** lym cannot verify whose word the approval rests on; the coordinator's spec says it is the operator's alone, at every autonomy level.

**Rationale:** The pilot must show quality, correctness and cost before the rest is spent.

### D13 — Spot checks take the place of Code-Review

**Decision:** When an area's blocks are all settled, `lym rewrite sample <area>` draws 5% of the settled blocks at random, and at least two.
It records the draw and prints one ready Agent call per checker.
A checker reads the diff and the code it describes, holds them against the skills and the checklist,
and writes a report that lists each error with file, symbol, class and evidence.
`lym rewrite verdict <area>` reads the reports and computes errors per hundred changed comments.
The limit is 5.

- Above it, the area is done again as a whole, and its next sample is a new draw.
- Below it with errors, `verdict` makes the blocks that hold them pending again, with the errors in their next prompts,
  and the area passes when those blocks settle.
- With no errors, the area passes.

A second failure above the limit stops the area for the operator.

`redo <area>...` puts the files of each named area back to their base, and makes the blocks pending, in one commit that names them.
A file's base is its content at the parent tip last merged into the run.

A settled block that `verdict` or `reopen` makes pending again starts from its files as they stand, with its anchors computed anew.
Those verbs record it in an empty commit that names the block as reopened.
Any other step that reopens a block, `redo`, `refresh` and `reopen` included, clears its area's pass, so the area is sampled again.

**Bound:** `redo` discards only this rewrite's own commits in the named areas' files, never a change the parent brought in.

**Rationale:** The operator ruled out a review of the whole diff.
Checkers belong to the coordinator, so no lead judges its own area.
Going back to the base gives the second pass the original facts, not a text already found wrong.

### D16 — Meeting other runs

**Decision:** The coordinator's spec sets this order.

1. At the start it lists the runs in flight with `lym loom peers` and tells the operator which files they touch.
2. While it runs, `lym rewrite refresh` merges the parent branch in through `internal/fabricengine`.
   The merge `lym fabric merge-in` uses commits a clean merge at once, so fabric gains a merge that stops before its commit.
   `refresh` then writes the parent's versions and concludes with one merge commit, never a fast-forward.
   It refuses while a block is claimed or a file is dirty, bar the files of a merge an earlier `refresh` left open.
   It aborts such a merge first and starts again; until then `next` refuses and names `refresh`.
   When that merge's commit has already landed, `refresh` finishes the merge instead, since fabric refuses to abort it.
   No block reads as reopened before the merge commit.
   Every file of the rewrite the parent changed takes the parent's version, conflicted or not, and its blocks are replanned and pending.
   A file the parent added joins the area of its directory, and one it removed leaves.
   The merge commit names the reopened blocks.
3. Before the end it asks its parent to hold new starts and let the runs in flight land first.
   Then it refreshes a last time, redoes what that reopened, gates and finishes.
   The operator can choose to land at once instead; the other runs then resolve the conflicts at their own landing.

lym adds no lock and holds no run back by itself.

**Bound:** `refresh` discards this rewrite's version of the files the parent changed and nothing of the parent's.

**Rationale:** Redoing a file is cheap and safe, while an LLM's merge of two versions of thousands of comments is neither.
The rewrite changes only files in its scope, so no conflict arises elsewhere.
A run's own landing gives conflicts two attempts and then stops.
The board's `isolated` field only affects dependencies and holds nothing back.

## Constraints

- `PATTERN-language-table`: the comment kind is declared in the table, with one registry covering every kind and a test that fails on a missing one.
- `PATTERN-stencil-ownership`: no stencil asks a lym-launched session to load a skill.
  The worker and checker prompts do name Skill calls, since a subagent has no launch line.
  Their stencils hold a marker only, and the text is Go wording in the Claude engine package, as the standing subagent passage is.
  A stencil that held the text itself would fail `TestStencils_NoSkillLoadInstructions`.
- `PATTERN-shuttle-provider-seam`: reading a subagent's model, effort, skills, peak context and written paths goes behind shuttle's interface.
  Claude's transcript format stays in its engine package, where effort and peak context are the missing reads.
- `PATTERN-engine-parity`: the lead is a new launch-spec producer and takes an entry in the parity table, although only Claude can start it.
  Its git guard's switch is set by that spec, and both engines render the row.
- `PATTERN-shell-guard-table`: D10's git guard is a row of `internal/shellguard`'s table, never a deny of the Claude engine's own.
  Whether a Codex shell hook's payload carries `agent_id` is unverified, and no lead starts there.
- `PATTERN-fabric-boundary`: lym's own commits, restores and merges in the worktree go through `internal/fabricengine`.
- `PATTERN-lym-files`: the state directory's name is declared in `internal/lymdirs`.
- `PATTERN-config-layers`: every key of the new config module is classified; the spot-check numbers are Guard keys, so the local layer and `run_settings` cannot set them.
- Worker setup never rests on an agent definition's `skills` field, which skips a missing skill with only a debug warning (code.claude.com/docs/en/sub-agents).
- A session's foreground Bash call lasts at most one hour, so the coordinator runs `lym rewrite lead` as a background call of the Bash tool.
  - "A local session you work in from a terminal, the desktop app, or the VS Code extension has no time limit on background commands"
    (code.claude.com/docs/en/tools-reference); an unattended session has one, and the coordinator is a terminal session.
  - The call ends with its command or its session, by an explicit stop, or past 5 GB of output.
    Claude Code also stops it at critical memory pressure once the session has been idle for 30 minutes
    (code.claude.com/docs/en/interactive-mode).
  - Its end reaches the session as a queued `<task-notification>` message with the exit code, seen in this machine's transcripts.
    The documentation does not state this, and no call of hours has been observed.
  - A lead whose call ended early lives on in its pane, and D15's `status` and `lead` steps pick it up.
- Gate calls run in a main conversation, never in a subagent, so only the coordinator gates.

## Auto-mode assumptions

- `docstring_short` also takes short comments inside functions, which is wider than the operator's "existing, short docstrings of symbols".
- `doc_large` on Opus and the 5-line limit are the writer's picks; the entry gives no default for them.
- Three pilot blocks per kind, the sampling share, the error limit, the area size and 40 anchors per block of a split file are first values, all settings the operator can change in the session.

## Open risks

## Acceptance criteria

- D1, D5, D12: a flow over the CLI on a hub fixture (tier1) runs `start`, `set`, `divide` and `approve`.
  It shows that settings survive a new process, that `agent=` sets every kind, and that a verb outside a rewrite worktree refuses.
  It also shows that `lead` and a non-pilot `next` refuse before `approve` and after a later model change.
- D13: tier0 rows show the sample's size for a given share, the error rate for given reports and the outcomes pass, blocks reopened, area redone and stop.
  They also show that reopening a block after the area's pass clears that pass.
- D13, D16: a flow (tier1) refreshes after the parent changed one file of the rewrite cleanly and another in conflict.
  Both hold the parent's version with their blocks pending, and a later `redo` of the area keeps the parent's change.
  `refresh` refuses while a block is claimed.
