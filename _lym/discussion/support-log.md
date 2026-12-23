# Support log — repo-rewrite

## Interview

The session ran autonomously with no advisor, so each turn is a question the writer answered itself.

**Turn 1 — What did the exploration settle?**

- `run_settings` can set `sampler.code_review` and `sampler.agent` for one task, and false is already the default of the first.
- The sampler prompt has no slot for a task's own instructions, but the entry body reaches the session through Record-Write.
- lym has no comments-only proof, no concurrency-safe commit helper for code, and no path guard for a writable session.
- `isolated` affects dependencies only.
- Claude Code 2.1.357 allows 64 subagents at once and three nesting levels, and its transcripts carry model and effort per message.
- The earlier run's records hold no dividing program, worker prompt or block state, so nothing can be reused.
- That run took almost 20% of a weekly budget by the operator's own message, so the pilot projects the cost.

**Turn 2 — One task or two?** Two, one per campaign, with the code task first.

**Turn 3 — Where do the coordinator's instructions live?** In a spec the task body points to.

**Turn 4 — How can Haiku take short docstrings and Sonnet long ones, when no two workers may share a file?** Two passes over the file, never at once.

**Turn 5 — How is the worker's setup guaranteed?** Explicit values in the Agent call and Skill calls in the prompt, all read back from the transcript before the work is accepted.

**Turn 6 — Who commits?** lym, one block at a time under a lock.

**Turn 7 — How does the code campaign stay testable in one worktree?** Waves with a gate between them, and no change to names used outside a package.

**Turn 8 — How does the run land among others?** In a quiet hub by default, after a last merge of the parent.

**Turn 9 — Lens review.** Six forks reviewed the first version, and all six returned a report.
Findings are numbered as in each lens's report.

Interactions:

- 1, base undefined after `refresh`: fixed; D13 defines a file's base as the last merged parent tip's version.
- 2, anchors stale after `refresh`: fixed; D16 takes the parent's version of every campaign file it changed and replans the blocks.
- 3, formatter against the proof: fixed; D10 formats only files that were clean before.
- 4, repairs and renames without an owner: fixed; a `repair` kind and verb (D6, D13, D14).
- 5, pilot blocks outside areas: fixed; areas come first (D12).
- 6 and 7, approval against `set` and `next`: fixed (D5, D12).
- 8, replanning live areas: fixed (D5).
- 9, a block with no edits: fixed; completeness check and an empty commit (D10).
- 10, a reopen with no commit: fixed; the commit is always made (D13, D16).
- 11, whole-range proof against hand-resolved files: fixed; no conflict can arise outside the campaign's files (D16, D17).
- 12, the coordinator told to edit: fixed (D3).
- 13, growth outliers: fixed (D9).
- 14, lint on another pass's lines: fixed; only findings at the block's own comments count (D10).
- 15, two meanings of `verdict`: fixed; `wave --green` with a bound (D14).
- 16, recovery of pilot claims: fixed; recovery follows the claim, not the area (D15).

Existing paths:

- 1, two leads on one area: fixed (D15).
- 2, output file and session of a repeated lead: fixed; role and file hold the attempt (D15).
- 3, skill check of a resumed lead: fixed (D8).
- 4, lint base: fixed; the merge base (D10).
- 5, records at landing unproven: fixed; the records main branch was read and tracks only config and `shed` files (D15).
- 6, `finish` with live leads: fixed (D17).
- 7, the standing skills sentence: fixed (D8).
- 8, the lead's deadline: fixed; a setting of 12 hours (D4).

Bound breaker:

- 1, an unfinished block settles: fixed; completeness check (D10).
- 2 and 3, base and anchors: fixed, as interactions 1 and 2.
- 4, end-of-line comments: fixed; their anchor is their line's first token (D7).
- 5, a foreign write committed under the wrong block: fixed; ownership also reads the other live claims (D10).
- 6, no guard against a worker's git commands: fixed for leads, with the bound stated for the pilot (D10).
- 7, approval bypassed through `next`: fixed (D12).
- 8, a live lead: fixed, as existing paths 1.
- 9, a stale `finish`: fixed (D17).
- 10, trailers of another rewrite: fixed (D15).
- 11, the wave gate rests on a claim: fixed; the bound is stated (D14).
- 12, the coordinator told to edit: fixed (D3).
- 13, a renamed declaration's old block: fixed (D18).

Walkthrough:

- 1, 2, 3, 4, 9, 10, 12 and 13: fixed, as the matching findings above.
- 5 and 6, repairs and renames: fixed, as interactions 4.
- 7, the name rule against in-package tests: fixed; the code campaign claims by package (D7, D14).
- 8, missing docstrings: fixed; quarry finds them (D6).
- 11, pilot redo and the checklist: fixed (D12).
- 14, a rejected block's new files: fixed (D10).
- 15, the lead's output file: fixed (D4).

Board scope:

- 1, whether scribe 1.1.0 is the awaited version: kept as a question for the parent under `## Open risks`.
- 2, the rename session without skills: fixed; renames are repair blocks under D8.
- 3, Haiku's scope wider than the operator's words: fixed; stated as an assumption.

Leanness:

- 1, 2, 3, 5, 7, 8, 9, 11, 12 and 13: fixed.
- 4: fixed, as interactions 15.
- 6: fixed in part; the index clash and the two attempts stay as facts.
- 10: fixed; Haiku's weakness and the usage limit are handled by D12 and D15 and left the open risks.

## Rejected alternatives

- **A new recipe.** `sampler` already gives an interactive session, no Code-Review and the normal landing.
- **Rewrite text in the sampler stencil.** Every sampler run would carry it.
- **One task with both campaigns.** The comments-only proof could not cover the final diff.
- **A whole file to one model by its heaviest comment.** Simpler, but it sends most short docstrings to Sonnet, against the operator's default.
- **Claude Code agent definitions with `model`, `effort` and `skills`.** They would save a turn per worker, but a missing skill is skipped silently and plugin skill names are undocumented there.
- **A hook that refuses an edit outside the worker's block.** A hook does not know which block a subagent holds without a further registration step; the check at `settle` catches the same case.
- **A worktree per lead.** It gives a clean gate per lead but needs merges between them, and a run owns one worktree.
- **Go starts the workers itself, with no leads.** It departs from the shape the operator asked to keep.
- **Choices in the worktree's tracked config file.** They would land with the task and reach later worktrees.
- **Keeping cleanly merged files at a refresh.** It would save some rework, but their anchors shift and their new comments stay unread.
- **Pausing every other run at the landing.** A hub pause also stops the rewrite itself.
- **Bare package names as a lint finding, in backticks or not.** Many are ordinary words.
- **Rejecting every shell change of a file.** A code worker moves declarations with `lym quarry move`, a shell command.
- **Formatting on a copy, or writing other files back after the formatter.**
  A copy loses the repository's formatter config, and writing back can overwrite an edit another worker makes meanwhile.

## Review rounds

**Round 1** — verdict BLOCKING.
Every finding but F30 was fixed in the decision record; F30, whether scribe 1.1.0 is the awaited version, is with the run's parent.
The round's fixer-report says what changed for each finding.

**Round 2** — verdict APPROVED.
Both carried findings were fixed in the decision record: the completeness check of a rename block (D10) and the format step after the pass (D17).

## Question ledger

- Module name: `rewrite`; a textile name such as `fulling` says less. Auto-pick.
- One or two board tasks: two. Auto-pick.
- Default model for code, tests and repairs: Sonnet at medium effort. Auto-pick; the operator confirms it in the session.
- Checker model: Opus at medium effort, since a small sample judges much work. Auto-pick.
- Sampling shares of 5% and 15%, error limit 5 per hundred, three pilot blocks per kind, 60 blocks per area, 40 anchors per block of a split file. Auto-pick.
- Lint limits of 15 lines and 40 in `doc.go`. Auto-pick from scribe's 10-line guidance and the median `doc.go` of 43 lines.
- Terms coordinator, lead, worker, block and area. Auto-pick; "sub-orchestrator" collides with the glossary's orch.
- Claude only. Auto-pick; the gap belongs with the board note `codex-engine-parity`.
- Whether scribe 1.1.0 is the version the entry waits for: open, for the run's parent.
- Whether an agent definition's `skills` field takes a plugin's skill name: open, and the design does not depend on it.
