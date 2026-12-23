# Rewrite a whole repository to new writing and coding rules, from one lym command

`repo-rewrite` · Note · sketch, loom, shuttle, lint, docs

Decision record: [Sketch](decision-repo-rewrite.md)

## Wanted (operator, 2026-12-23)

A repository's code, tests, docstrings and docs must be rewritten as a whole when its writing or coding rules change.
The operator does this in several repositories that all run lym, so it is a built-in function of lym, not a script of one repository.
The first use is loomyard itself, under the new scribe skills.
This task designs the function; it rewrites nothing.

Operator decision (2026-12-23), each point:

1. A lym command puts a finished draft task on the board, with ready instructions for the whole rewrite.
2. The task is interactive, a `sampler` run.
   Its session works out with the operator what the rewrite covers and focuses on, and runs a pilot with the operator,
   before it starts any sub-orchestrator.
3. The pilot must run first and show the quality and correctness of the result.
4. No Code-Review of the diff: far too much changes.
   Spot checks take its place, and the pilot shows what they must look for.
5. In the interactive part the operator chooses the model and the effort of each kind of work, and can say it broadly:
   "sonnet on everything", or up to Opus on large doc files.
6. The defaults:
   - Haiku 5.5 at medium effort for existing, short docstrings of symbols.
   - Sonnet at medium effort for the larger docstrings and for pure doc files.
7. It is essential that every agent loads the relevant scribe skills, every single one, coordinator and sub-orchestrators included.
8. The operator goes through the finished Sketch with the orch before it is promoted to its raddle run.

## The shape that worked before

The operator's description of the last rewrite of every comment in loomyard, to be kept:

- One main coordinator on Opus, which writes nothing itself and only orchestrates.
- About six sub-orchestrators on Sonnet, each in a Reed window of its own, started by the coordinator with `lym shuttle run`.
- Up to 20 workers under each, so up to 120 at once, and never two in the same file.
- A program divides the files into blocks for the workers.
  Haiku 5.5 is far cheaper under 100k of context, so a block aims at about 75k for a Haiku worker.
  A block for a Sonnet worker aims at about 200k.

About 450 Sonnet and 2,500 Haiku workers took part.
In a later rewrite of another repository Haiku proved too unreliable for technically heavy docstrings, and Sonnet did all of them.

## What went wrong before

From the records of `comment-cleanup`, landing `f7465bd86`, Bolt tag `refs/tags/archive/comment-cleanup/dd143ece7387`,
and from the operator:

- The first 502 workers loaded no skill, and every file had to be covered again.
- Haiku ran at xhigh effort, where medium is enough.
- The dividing program missed its target and was adjusted several times.
  The three pilot workers on Haiku peaked at 218,860, 219,497 and 269,342 tokens.
  The size to aim by is a worker's peak context as its transcript shows it, not the size of the source.
- Several files were edited by more than one worker at once.

What it did well: the writer proved that only whole-line comments had changed.

## Proposed design, for the Discussion to test

These are the orch's proposals, not decisions.

- **No new recipe.** The command files a `sampler` task with `sampler.code_review` false.
  Whether `run_settings` can set that key for one task is unverified.
  The sampler session's prompt is general today, so the design says where the rewrite's own instructions live.
- **Language and skills** come from the hub's `language.yaml`, so the command fits any language lym knows.
- **Choices are data.** The session stores the operator's choice of model, effort and context target for each kind of work.
  A limit such as "Opus for doc files over a size" can be stored too.
  A choice changed after the pilot divides the affected work again.
- **lym divides the files itself**, without an LLM: each file has one owner,
  and the pilot's measured peak context calibrates the block size for each model.
  Opus has no known target yet, so the pilot finds one.
- **The pilot** covers a few blocks from each kind of work, and is repeated until the operator approves its diff.
  It can run two models on the same docstrings, so the operator can compare them.
- **Model, effort and skills are set explicitly** for every worker and never inherited.
  lym reads them back from each worker's transcript and rejects the work of a worker that differs.
  Claude Code agent definitions can name `model`, `effort` and `skills`;
  whether `skills` takes a plugin's skill name is undocumented, so test it.
  Check the limits on concurrent and nested subagents too, since 20 under each sub-orchestrator depends on them.
- **Spot checks:** fresh agents read a random sample from each area.
  An area with too many errors is done again as a whole.
- **Mechanical proof:** for docstrings and comments, lym proves that nothing but comments changed, for each language it supports.
  Finalize's gate runs as usual.
- **Two campaigns:** code and tests go first, as a run of their own with denser spot checks,
  since such a rewrite can change behavior and only the gate and the spot checks guard it.
  Docstrings and docs follow.
  Renames that cross packages are gathered at the end.
- **Resume:** the state of each block is on disk, so a stopped run goes on where it stood, on another account too.
- **Landing:** the diff touches most files, so the design says how the run meets other runs in flight.

Scribe's skills say an ordinary change covers only the docstrings of the functions it touches,
so the campaign's instructions must state their wider scope.

## Taken in from `comment-cleanup`, GitHub issue #536

Agents write many comments that say how another package, tool or caller behaves.
They go stale when that part changes, a later agent trusts them, and one change of behavior forces comment edits across the repository.
Scribe's rule says a docstring tells WHAT and never HOW, and names no other package, tool or caller, but nothing in lym enforces it.
`lym loom lint-comments` checks only wrapped breaks and line length.

Measured on `528af50ab`, Go files without tests:

- 149,628 comment lines against 464,093 code lines.
- 559 comment blocks longer than 15 lines, 379 of them outside `doc.go`.
  The longest, `internal/dobbyengine/doc.go`, is 999 lines.

Asked for:

1. A finding in `lint-comments` for a new or grown comment block over a fixed number of lines, with a limit of its own for `doc.go`.
2. A finding for a new comment line that names another package or tool of the repository.
3. The existing comments cut to the rule.
   The rewrite of loomyard does this, so it needs no pass of its own.

The two checks can be a part of their own, and the rewrite can use them to verify its result.
Check them against the new scribe skills first, which are not landed yet.

## Not in this task

- Rewriting any repository's code or docs.
  Loomyard's own rewrite waits for the new scribe skills, the farm and the test cuts of project `test-cut`.
- Any change to scribe.

## Operator decision (2026-12-23, after the walk-through)

This Sketch is only the tool, and it is built at once. Running a rewrite with it is a separate `sampler` task, another time.

The first version takes docstrings, comments and doc files only. Cut from the record before its raddle:

- The rewrite of code and tests: the code campaign with its waves, the rename blocks and the repair blocks.
- The comparison of models in the pilot. The operator chooses the model.
- The finer ownership rules of `settle`.
- D18 and D19, the two comment lint findings, which become an entry of their own.

Everything else in the record stays.
