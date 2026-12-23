# Rewrite a whole repository to new writing and coding rules, from one lym command

## Goal

One lym command files ready draft tasks that rewrite a repository's code, tests, docstrings and docs to changed rules.
The task runs as an interactive `sampler` session, the coordinator:
it settles scope and models with the operator, runs a pilot, and then directs many workers through leads.
lym's Go code does everything that needs no judgment:
dividing files, claiming blocks, checking each worker's model, effort and skills, proving that only comments changed,
committing, sampling for spot checks and resuming.
The change also adds two findings to `lym loom lint-comments`, which the rewrite uses on its own result.

## Scope

In:

- A module `rewrite`: its verbs, config, state, stencils and coordinator spec.
- A comments-only proof for each language with a row in lym's language table.
- Two `lint-comments` findings for Go: a comment block that is too long, and a comment that names another package or tool.
- The glossary, PATTERN and docs text these need.

Out:

- Rewriting any repository's code or docs, loomyard's included.
- Any change to scribe.
- A new recipe, and any change to `sampler`'s rows.
- Rewrites on Codex (D8).

## Decisions

### D1 — A new module, `lym rewrite`

**Decision:** The function is a cobra module `rewrite` with three packages:
`internal/rewritecore` (new) holds the rules as pure functions,
`internal/rewriteengine` (new) holds reads and effects,
and `internal/rewritecli` (new) holds the verbs.
The verbs are `file`, `spec`, `start`, `set`, `checklist`, `divide`, `approve`, `lead`, `next`, `settle`, `raise`, `sample`, `verdict`, `repair`, `redo`, `wave`, `refresh`, `status` and `finish`.
Every verb but `file` and `spec` works only in the worktree of a rewrite task and refuses elsewhere, naming `lym rewrite file`.

**Rationale:** The work is one concern with its own state, and the rules of dividing, claiming and accepting are testable without git or an LLM.

### D2 — `lym rewrite file` files two draft sampler tasks, code first

**Decision:** The verb files one task per campaign.
The `code` campaign covers code and tests; the `text` campaign covers docstrings, comments and doc files.
The text task gets `depends_on` the code task.
`--campaign code|text` files one alone, and `--slug`, `--project` and `--depends-on` are passed through to the board.
Each task has recipe `sampler`, `run_settings` with `sampler.code_review` false and `sampler.agent` `opus[high]`, and a body from a stencil.
Both stay drafts: the verb never releases.
It sets the caller's strand name on the board config, so the board's own guard refuses a run's agent.
It refuses a slug the board holds.

**Rationale:** A code rewrite can change behavior and is guarded by the gate and spot checks, while a text rewrite has a mechanical proof.
Separate runs keep that proof whole over the text diff.
`run_settings` accepts both sampler keys for one task today, and false is also `sampler.code_review`'s default.

### D3 — The coordinator's instructions are a spec, and the task body points to it

**Decision:** `lym rewrite spec` prints the coordinator's instructions, a shipped spec under `contracts/specs/`.
The body stencil states the campaign and the goal and tells the session to run `lym rewrite spec` and follow it.
The sampler stencil does not change.
The spec states that the campaign's scope is wider than scribe's rule for an ordinary change,
and that the pilot's approval and every change of model come from the operator, never from the parent alone.
It also states that the coordinator edits no repository file:
its one direct change is to commit or restore a dirty file no worker explains, on the operator's word.
Leads, workers and checkers each have a stencil that lym renders.

**Rationale:** The sampler's prompt is general and carries only the decision record's path;
Record-Write copies the entry body into that record, so the body reaches the session.
One job text per role keeps `PATTERN-one-job-text`.

### D4 — Roles: coordinator, lead, worker, checker

**Decision:**

- The coordinator is the sampler session.
- A lead is a session of its own in its own pane, started by `lym rewrite lead <area>`.
  The verb renders the lead's prompt and runs it in process through the shuttle runner that `lym shuttle run` uses.
  A lead takes one area, writes a short closing report as its output file, and ends; a fresh lead takes the next area.
- A worker is a fresh subagent of a lead, or of the coordinator for pilot and repair blocks, and takes one block.
  Its spawner learns that it ended from Claude Code's completion message.
- A checker is a fresh subagent of the coordinator that reads a sample and edits nothing.

Defaults are 6 leads at once, 20 workers per spawner and a lead deadline of 12 hours, all settings.
`lym rewrite lead` refuses above the lead limit, and `next` never hands out more blocks than the worker limit.
Both count under the rewrite's lock.

**Rationale:** This is the operator's proven shape.
One area per lead bounds a lead's context, which grew very large in the earlier run.
Claude Code 2.1.349 and later allow 64 subagents at once per session and refuse above that (code.claude.com/docs/en/sub-agents and env-vars; installed version 2.1.357).
Workers are the first nesting level, inside the default depth of three.
Shuttle's own deadline default is 30 minutes, and a timed-out run is not resumed.

### D5 — Choices are settings in the rewrite's own state

**Decision:** A per-worktree config module `rewrite` holds the defaults, which a hub or a task's `run_settings` can change.
`lym rewrite start` copies the resolved values into the rewrite's settings file, and from then on only that file is read.
`lym rewrite set <key>=<value>` changes it, and `lym rewrite set agent=<spec>` sets every kind of work at once.
The settings hold, for each kind of work, the model spec, the context target and the skills.
They also hold the lead and checker model specs, the limits of D4, the area size, include and exclude patterns and the spot-check numbers.

`start` leaves out generated files, the language row's fixture directories and files a Go embed directive names, and lists them.
Which of those to take in, and which other files are prompts a program reads, the coordinator settles with the operator.

A changed setting never touches settled or claimed blocks.
The next `divide` replans the unclaimed blocks it affects.
An area with a settled or claimed block keeps its files, and a block id is never used twice.

**Rationale:** The operator's choices belong to one run and must survive a restart.
A worktree's tracked config file lands with the task and reaches later worktrees (`PATTERN-config-layers`).

### D6 — Kinds of work and their defaults

**Decision:** The kinds are:

| Kind | Covers | Default agent | Context target |
|---|---|---|---|
| `docstring_short` | an existing comment block of at most 5 lines | `haiku[medium]` | 75,000 |
| `docstring_long` | a longer block, and a docstring that is missing | `sonnet[medium]` | 200,000 |
| `doc` | a doc file | `sonnet[medium]` | 200,000 |
| `doc_large` | a doc file above a size the operator sets; off by default | `opus[medium]` | 200,000 |
| `code` | production source | `sonnet[medium]` | 200,000 |
| `test` | test source | `sonnet[medium]` | 200,000 |
| `repair` | listed errors, a red gate's failures or one approved rename | `sonnet[medium]` | 200,000 |

The 5-line limit is a setting.
Comments inside functions count by their block's length like docstrings.
Missing docstrings are found with quarry, which lists each symbol with its start and its doc text.
The lead's default is `sonnet[medium]` and the checker's is `opus[medium]`.

**Rationale:** The operator named Haiku for short docstrings and Sonnet for larger ones and for doc files, all at medium effort.
Writing a missing docstring needs an understanding of the code, so it goes to the stronger model.
In loomyard 94% of the 78,828 whole-line `//` comment runs hold at most 5 lines, so Haiku still takes most of them.
200,000 is the starting target for Opus, for which no target is known; the pilot measures it.

### D7 — lym divides the files, and a file has one worker at a time

**Decision:** `lym rewrite divide` makes areas and blocks with no LLM.

- An area is a set of whole files, contiguous in the directory tree, with the files of one package together, and holds at most 60 blocks.
  A file belongs to one area.
- A block is one kind of work on a list of files, sized by D9.
  In the text campaign a source file can stand in two blocks, one per docstring kind.
- In the text campaign `next` never hands out a block while another claimed block holds one of its files.
  In the code campaign it never hands out two blocks of one package at once, and a package's `test` blocks wait for its `code` blocks.
- Each comment is addressed by its anchor, a code token's index plus the comment's order there.
  The token is the next one for a comment on its own line, and the first one of its line for an end-of-line comment.
  A block's docstring work is a list of anchors.
- A file above the target is a block alone; a source file's anchors can be split over several blocks, which then run one after another.

**Rationale:** The operator wants Haiku on short docstrings and Sonnet on longer ones, and most source files hold both.
Two passes that never overlap keep that choice and still give a file one editor at a time.
An anchor holds through every text pass because the code does not change, and it stays the same when an end-of-line comment moves above its line, as scribe asks.
`refresh` is the one step that changes code, and D16 replans what it touches.

### D8 — Model, effort and skills are explicit, and read back from the transcript

**Decision:** `lym rewrite next` prints one ready Agent call per block: model, effort, description and prompt.
The prompt's first instruction is one Skill call for each of the kind's skills.
The spawner passes those values as printed.
A lead's launch replaces the standing sentences on subagent effort and skills with one that says so, and the coordinator's spec says the same.

`settle` finds the worker's transcript by the claim token in its first message and rejects the block unless:

- every assistant message ran on the model the block names, after the model registry resolves the alias;
- every assistant message carries the block's effort;
- every skill of the kind has a successful Skill result, before the first edit where there is one.

A kind's skills are `scribe:prose` for doc files.
Every other kind adds `scribe:code-quality` and the hub's `language.skills`, and `test` and `repair` add `scribe:testing`.
A kind with no skills is refused.
A lead loads every skill any kind of its campaign uses, since lym turns a plugin on only in a session that preloads one of its skills.
`lym rewrite lead` stops a lead whose transcript, read whole, does not show those skills loaded.
`start` refuses until the coordinator's transcript shows its role's skills loaded.
Checkers load the skills of the kind they check, and `verdict` applies the same three checks to them.

The module runs on Claude alone.
On another engine `start` and `lead` refuse and name the setting that chooses Claude.

**Rationale:** The first 502 workers of the earlier run loaded no skill, and Haiku ran at xhigh.
Skill calls by a subagent are recorded: transcripts on this machine show general-purpose subagents loading `scribe:prose` and other plugin skills with a `success` result.
The same transcripts carry `message.model` and `effort` on each assistant entry (Claude Code 2.1.357).
A resumed lead skips the load turn, so its check reads the whole transcript.
Codex gives no model choice per subagent in lym, and its transcripts are not read.

### D9 — Block size comes from measured peak context

**Decision:** A worker's peak context is the largest sum of input, cache read and cache write tokens of any one request in its transcript.
Its start context is that sum at the first request after its last skill load.
Its growth is peak minus start, divided by the bytes of the block's whole files, also when the block holds only some of a file's anchors.
For each kind and model lym uses the 90th percentile of growth and of start context, over accepted blocks of at least 10 KB.
A block is filled until start context plus bytes times growth reaches the kind's target.
Before any measurement, growth is 1.25 tokens per byte and start context is 20,000.
Every `divide` uses the measurements so far, so running it after the pilot recalibrates what is still pending.
A block that passes its target settles all the same, and `status` counts it.

**Rationale:** The earlier pilot workers got 200 KB of source and peaked at up to 269,342 tokens, about 1.25 tokens per byte above the assumed start context.
The percentile and the 10 KB floor keep one odd block from shrinking all later ones.
Haiku 5.5 costs five times as much per token when a prompt passes 100,000 tokens (platform.claude.com pricing page), so 75,000 leaves room.

### D10 — `settle` accepts or rejects a block and makes its commit

**Decision:** A worker never commits.
When a worker ends, its spawner runs `lym rewrite settle <block>`.
Under the rewrite's lock, `settle` runs these checks in order:

1. completeness: the transcript ends in a normal turn end, its last message lists every file of the block as changed or as needing no change, every file was read, and every missing docstring of the block now exists;
2. the transcript check of D8;
3. ownership: the worker wrote only the block's files, or in the code campaign only files of the block's package, new ones included,
   and no other live claim's worker wrote one of the block's files;
4. the language row's formatter over the block's files, in the text campaign only over files that were clean under it before the block;
5. for the text campaign, the proof of D11;
6. for a hub whose row takes the comment lint, `lint-comments` against the merge base with the parent, counting only findings at the block's own comments.

A block that passes is committed alone, by path, through `internal/fabricengine`.
The commit's trailer names the rewrite and the block, and a block with nothing to change gets an empty commit.
A block that fails has its files put back to `HEAD`, its new files removed, and is pending again with the reasons added to its next prompt.
After two rejections it is stuck, and the coordinator decides.

`next` refuses a block with a file that is already dirty.
A write outside the block's bounds also puts that file back when no claim holds it;
when a claim does, that block is rejected at its own settle.
A dirty file no transcript explains is never restored: `settle` reports it, and the area cannot close until the coordinator has dealt with it.

A lead's launch carries a guard that refuses, inside its subagents, every git command that writes the worktree, the index or a ref.
Claude Code's hook input names a subagent by `agent_id`, which lym's fork guard already reads.

**Bound:** `settle` discards only uncommitted changes, only in files that were clean at the claim or that the transcript shows the worker wrote.
The git guard does not cover the coordinator's own workers; their prompt forbids those commands, and few of them run at once.

**Rationale:** One committer under a lock avoids the clash of many agents on git's index.
Without the completeness check a worker that stopped after three of forty files would pass every other check.

### D11 — The comments-only proof compares code, by language

**Decision:** A package `internal/commentproof` (new) splits a source file into its code token stream and its comments with their anchors.
Two versions pass when their code streams are equal and every comment outside the block's anchors is byte-identical.
The language table gets a comment kind per row, and the package holds one registry entry per kind.

| Kind | Reader | Compared as code |
|---|---|---|
| `go` | the standard library's scanner | directives, build constraints, cgo preambles, example `Output` comments, the generated-file marker |
| `csharp` | tree-sitter | preprocessor lines, the auto-generated marker |
| `python` | tree-sitter | shebang and encoding lines, `type:`, `noqa`, `pragma` and similar tool comments |
| `typescript` | tree-sitter | triple-slash references, `@ts-` and lint directives, pure annotations |
| `rust` | tree-sitter | code blocks inside doc comments, which run as tests |
| `none` | none | every source file is refused, so a text campaign there covers doc files only |

A Python docstring, the string that opens a module, class or function body, counts as a comment.
A file that does not parse, before or after, fails the proof.

A doc file has a proof of its own: its metadata block and its template markers are unchanged, and every relative link resolves.

**Bound:** The proof does not see code that reads its own docstrings at run time, nor whether a comment is true.
The gate and the spot checks cover those.

**Rationale:** A check on line prefixes cannot tell a comment from a line inside a raw string.
The tree-sitter grammars for these languages are already in `go.mod` through quarry, and lym already links them with cgo, so using them adds no module.
Quarry's own interface gives docstring text but no span.

### D12 — The pilot comes first, and the operator's approval opens the rest

**Decision:** `lym rewrite divide` makes the areas, and `divide --pilot` then marks three blocks of each kind in use, spread over the tree.
Pilot blocks belong to their areas like any other block.
The coordinator starts their workers itself, they settle as usual, and it goes through the diff with the operator.
What the operator objects to becomes lines the coordinator adds with `lym rewrite checklist --add`;
every later worker and checker prompt carries the checklist.
`redo --pilot` runs the pilot again until the operator is satisfied.

`divide --pilot --compare <spec>,<spec>` runs the same blocks once per model.
Each result is kept as a patch in the rewrite's state, the files are put back, and the blocks stay pending.

`status` shows the pilot's peak contexts, rejections and tokens per kind, and the number of workers and tokens they project for the whole campaign.

`lym rewrite approve` records the operator's approval and the settings it covers.
Without a valid approval `lead` refuses, and `next` hands out pilot blocks only.
An approval lapses when a kind's model, effort or skills, the 5-line limit, the `doc_large` size or an include or exclude pattern changes.

**Bound:** lym cannot verify whose word the approval rests on; the coordinator's spec says it is the operator's alone, at every autonomy level.

**Rationale:** The pilot must show quality, correctness and cost before the rest is spent.

### D13 — Spot checks take the place of Code-Review

**Decision:** When an area's blocks are all settled, `lym rewrite sample <area>` draws settled blocks at random:
5% in the text campaign and 15% in the code campaign, and at least two blocks.
It records the draw and prints one ready Agent call per checker.
A checker reads the diff and the code it describes, holds them against the skills and the checklist,
and writes a report that lists each error with file, symbol, class and evidence.
`lym rewrite verdict <area>` reads the reports and computes errors per hundred changed comments, or per hundred changed functions in the code campaign.
The limit is 5.

- Above it, the area is done again as a whole, and its next sample is a new draw.
- Below it with errors, a repair block takes them, and the area passes when that block settles.
- With no errors, the area passes.

A second failure above the limit stops the area for the operator.

`lym rewrite repair` makes a repair block from an area's listed errors, from named files after a red gate, or from one approved rename.
It prints the Agent call for a worker of the coordinator, and D8 and D10 hold for the block.
A repair block may write the files it names in any area, and in the text campaign every comment in them.

`redo <area>` puts the area's files back to their base, removes files the rewrite created there, and makes the blocks pending, in one commit that names them.
A file's base is its content at the parent tip last merged into the run.

**Bound:** `redo` discards only this rewrite's own commits in the area's files, never a change the parent brought in.

**Rationale:** The operator ruled out a review of the whole diff.
Checkers belong to the coordinator, so no lead judges its own area.
Going back to the base gives the second pass the original facts, not a text already found wrong.

### D14 — The code campaign runs in waves and keeps names that others use

**Decision:** A code worker keeps the name, signature and behavior of everything used outside its package,
and updates the package's own uses and tests of what it changes.
A change it wants beyond that it reports with `lym rewrite raise`, as a rename request.
A wave is one area per lead.
When a wave's areas are settled and no worker runs, the coordinator runs `lym gate test` over the changed packages and records a green result with `lym rewrite wave --green`.
`next` hands out no block of a later wave before that.
A red gate's failures go to repair blocks.
After the last wave the rename requests the operator approves become repair blocks,
run one at a time with nothing else claimed and with the hub's `language.rename_tools`, and the gate runs again.
A rename block may write any file of the campaign's scope that uses the name.

The text campaign has no waves; its gate runs once, before `finish`.
There `raise` also takes a doubt, a comment the code contradicts, and the coordinator files what the operator wants kept as board notes.

**Bound:** `wave --green` rests on the coordinator's word.
A false one lets the next wave start on a red tree and nothing more, since Finalize's gate judges the whole result.

**Rationale:** Workers share one worktree, so a gate that runs while others edit judges a half-changed tree.
A name that keeps its meaning outside the package lets packages settle in any order.

### D15 — State is on disk, and a restart loses at most the running blocks

**Decision:** Settings, areas, blocks, claims, measurements, checks, raised items and the approval live under `_lym/rewrite/`,
written through `internal/state` and committed to the records branch by the rewrite's own verbs when an area closes, at an approval and at `finish`.
Like a run's discussion and usage files, they stay on the run's own records branch and its archive tag.
On a read, a block counts as settled when a commit after `start` carries this rewrite's id and the block's, whatever the state file says,
unless a later `redo` or `refresh` commit names the block as reopened.

A claim records the process of the session whose subagent holds it, and an area records its lead's strand.
When a claim's process is gone, the next `next`, `settle` or `lead` call first tries to settle the claim.
A claim whose transcript fails the completeness check has its files put back and is pending again, with no rejection counted.

`lym rewrite lead <area>` on an area whose lead is still live stops that session through shuttle first,
then releases its claims and resumes the same session, also on another account.
The lead's role name and output file hold the area and its attempt.
A continuation keeps the attempt, and `redo` raises it, so a redone area gets a fresh lead.

**Rationale:** Subagents live in their session's process, so a dead process proves the worker is dead.
The commit is the one durable fact of a settled block; a crash between commit and state write must not redo or lose it.
A coordinator that dies takes its `lead` calls with it while the leads' panes live on, and a second lead on the same area would break D7.
The records main branch of this hub tracks only config and `shed` files after every landing so far, so other `_lym` subtrees do not reach it.

### D16 — Meeting other runs

**Decision:** The coordinator's spec sets this order.

1. At the start it lists the runs in flight with `lym loom peers` and tells the operator which files they touch.
2. While it runs, `lym rewrite refresh` merges the parent branch in, through the merge that `lym fabric merge-in` uses.
   It refuses while a block is claimed or a file is dirty.
   Every campaign file the parent changed takes the parent's version, conflicted or not, and its blocks are replanned and pending.
   In the code campaign this holds for every file of the package.
   A file the parent added joins the area of its directory, and one it removed leaves.
   The merge commit names the reopened blocks.
3. Before the end it asks its parent to hold new starts and let the runs in flight land first.
   Then it refreshes a last time, redoes what that reopened, does the approved renames, gates and finishes.
   The operator can choose to land at once instead; the other runs then resolve the conflicts at their own landing.

lym adds no lock and holds no run back by itself.

**Bound:** `refresh` discards this rewrite's version of the files the parent changed and nothing of the parent's.

**Rationale:** Redoing a file is cheap and safe, while an LLM's merge of two versions of thousands of comments is neither.
The rewrite changes only campaign files, so no conflict arises elsewhere.
A run's own landing gives conflicts two attempts and then stops.
The board's `isolated` field only affects dependencies and holds nothing back.

### D17 — `finish` closes the rewrite, and `sampler-done` waits for it

**Decision:** `lym rewrite finish` passes when every block is settled or left out, every area has passed its check, no file is dirty, and no claim or lead is live.
In the text campaign it also runs the proof of D11 over every file changed from the merge base with the parent to `HEAD`,
and a changed file outside the campaign's scope fails it.
The pass is bound to that `HEAD` and lapses when `HEAD` moves.
`finish --leave-out <area> --reason <text>` drops an area on the operator's word:
its files go back to their base, and the reason goes into the closing summary.
`lym loom sampler-done` refuses in a worktree whose rewrite is started and has no valid pass, and names `lym rewrite finish`.
Describe, PR-Review and Finalize run as in any sampler run.

**Bound:** `--leave-out` skips the work and checks of the named area alone, and leaves none of its changes in the diff.

**Rationale:** Without this a rewrite could land half done.
The earlier rewrite changed 3,255 files and passed the later rows without a size stop.

### D18 — `lint-comments` finds comment blocks that are too long

**Decision:** A new or grown comment block is a finding above 15 lines, and above 40 in `doc.go`.
Grown means longer than the block at the same declaration in the base text.
A block that shrinks, or whose text stands unchanged in the base, is never a finding, also when its declaration was renamed.
Directives and generated files stay exempt, and the limits are constants beside the line-length limit.

**Rationale:** Scribe 1.1.0 asks for a second look above 10 lines, so a hard stop sits a little higher.
It says a package doc holds what the package is for and offers, while how its parts work goes in a design doc;
40 is close to today's median `doc.go`, 43 lines.

### D19 — `lint-comments` finds comments that name another package or tool

**Decision:** A new or changed comment line is a finding when it holds one of these, outside the file's own package:

- an import path or directory path of a package of the repository;
- `<package>.<Exported name>` where the package is one of the repository's;
- a backticked name of a package of the repository;
- a program the repository builds, followed by one of its verbs, in backticks.

A package name as a plain word is no finding, since many are ordinary words such as `state` and `lock`.
A package's own name and paths are exempt, and so is a file in the package that builds the program.
Both new findings run wherever the lint runs today, for Go rows only, and block as its other findings do.

**Rationale:** Scribe 1.1.0 says that no comment names another package, tool or process of the repository.
Only qualified forms can be told from prose without judgment; the rest stays with review.

### D20 — New glossary terms

**Decision:** These lines are added to `internal/heddleengine/glossary.md`:

- **rewrite**: a run that brings a whole repository to changed writing or coding rules, filed by `lym rewrite file`. Never: cleanup, migration.
- **campaign**: the half of a rewrite one run takes, `code` or `text`. Never: phase, project.
- **coordinator**: the sampler session that directs a rewrite and writes none of it. Never: orch.
- **lead**: a session the coordinator starts to run the workers of one area. Never: sub-orch, sub-orchestrator, orch.
- **worker**: the subagent that rewrites one block of a rewrite. Never for a farm.
- **block**: the files and kind of work one worker of a rewrite takes. Never: card, batch.
- **area**: the files one lead takes and one spot check judges. Never: module, block.

**Rationale:** "Sub-orchestrator" collides with **orch**, which is the operator's delegate session.

## Constraints

- `PATTERN-language-table`: the comment kind is declared in the table, with one registry covering every kind and a test that fails on a missing one.
- `PATTERN-stencil-ownership`: no stencil asks a lym-launched session to load a skill.
  The worker and checker prompts do name Skill calls, since a subagent has no launch line.
- `PATTERN-shuttle-provider-seam`: reading a subagent's model, effort, skills, peak context and written paths goes behind shuttle's interface.
  Claude's transcript format stays in its engine package, where effort and peak context are the missing reads.
- `PATTERN-engine-parity`: the lead is a new launch-spec producer and takes an entry in the parity table, although only Claude can start it.
  Its git guard is keyed to Claude, as the fork guard is.
- `PATTERN-fabric-boundary`: lym's own commits, restores and merges in the worktree go through `internal/fabricengine`.
- `PATTERN-lym-files`: the state directory's name is declared in `internal/lymdirs`.
- `PATTERN-config-layers`: every key of the new config module is classified; the spot-check numbers are Guard keys, so the local layer and `run_settings` cannot set them.
- Worker setup never rests on an agent definition's `skills` field, which skips a missing skill with only a debug warning (code.claude.com/docs/en/sub-agents).
- A session's foreground Bash call lasts at most one hour, so the coordinator runs `lym rewrite lead` as a background call of the Bash tool.
- Gate calls run in a main conversation, never in a subagent, so only the coordinator gates.

## Auto-mode assumptions

- The two campaigns are two board tasks, though the entry speaks of one task; `--campaign` files one alone.
- `docstring_short` also takes short comments inside functions, which is wider than the operator's "existing, short docstrings of symbols".
- `doc_large` on Opus, the 5-line limit and Sonnet for `code`, `test` and `repair` are the writer's picks; the entry gives no default for them.
- Three pilot blocks per kind, the sampling shares, the error limit and the area size are first values, all settings the operator can change in the session.

## Open risks

- The entry says the new scribe skills have not landed, while scribe 1.1.0 is installed on this machine since 2026-12-22 and holds the WHAT-not-HOW rule and the ban on naming other packages.
  Question for the run's parent: is 1.1.0 the version the entry waits for?
  If another is coming, D18's limits and D19's rule are checked against it.
- A run that stands past its waiting rows when the rewrite lands still meets the conflicts at its own landing.

## Acceptance criteria

- D1, D5, D12: a flow over the CLI on a hub fixture (tier1) runs `start`, `set`, `divide` and `approve`.
  It shows that settings survive a new process, that `agent=` sets every kind, and that a verb outside a rewrite worktree refuses.
  It also shows that `lead` and a non-pilot `next` refuse before `approve` and after a later model change, and that a compared pilot leaves the files unchanged and keeps two patches.
- D2: a flow (tier1) shows that `file` makes two drafts with the recipe, `run_settings` and dependency stated, that `--campaign` makes one, and that a run agent's strand is refused.
- D3: `Review:` the coordinator spec states the order pilot, approval, leads, spot checks, refresh, finish; the wider scope than scribe's ordinary rule; and that approval is the operator's.
- D4, D7, D9: table tests (tier0) over the dividing and claiming rules show that every file has one area and that no two claims share a file, or a package in the code campaign.
  They also show that blocks stay within target for given measurements, that an oversized file stands alone, that one odd small block does not change the size, and that `next` keeps to the worker limit.
- D6: a tier0 row shows a file with short, long and missing docstrings divided into the right kinds under a given limit.
- D8: a table test (tier0) over recorded worker transcripts rejects a wrong model, a wrong effort, a missing skill and a skill loaded after the first edit, and accepts a right one.
  It reads the peak context of each and compares it with a literal.
- D10: a flow over a real git worktree (tier1) settles a good block into one commit with its trailer.
  It rejects a block with a file its worker never finished, and one whose file another live worker wrote.
  It shows that rejected files are back at `HEAD`, that another claim's unsaved work is untouched, and that an unexplained dirty file is reported and kept.
- D11: one table test (tier0) over every language kind passes a comment-only change and an end-of-line comment moved above its line.
  It fails a changed token, a changed directive, a comment-like line inside a string and a changed comment outside the anchors.
  The registry test fails on a kind with no entry.
- D13: tier0 rows show the sample's size for given shares, the error rate for given reports and the outcomes pass, repair, redo and stop.
- D14: a tier0 row shows that `next` holds a later wave until the gate is recorded, and that a rename block is handed out only when nothing else is claimed.
- D15: the D10 flow also stops after the commit and before the state write, and shows that the block counts as settled.
  A claim whose process is gone is settled from a complete transcript and released from an incomplete one.
- D4, D15: a tmux test (tier2) with a stand-in provider shows that `lead` on an area with a live lead leaves one live session for it.
- D13, D16: a flow (tier1) refreshes after the parent changed one campaign file cleanly and another in conflict.
  Both hold the parent's version with their blocks pending, and a later `redo` of the area keeps the parent's change.
  `refresh` refuses while a block is claimed.
- D17: a flow (tier1) shows that `finish` refuses on an unsettled block and on a changed code token, that its pass lapses with a new commit, and that `sampler-done` refuses without a valid pass.
  `sampler-done` in an ordinary sampler run is unchanged.
- D18, D19: rows in the existing table tests of `internal/commentlint` (tier0) cover a new, a grown, a shrunk and an unchanged long block, the `doc.go` limit, each named form of D19, the package's own name and a plain word that is also a package name.
- D8, D9: one live trial on a small sandbox repository runs a pilot of one Haiku and one Sonnet block.
  The change description states each worker's model, effort, loaded skills, source bytes and peak context as `lym rewrite status` prints them from the transcripts.
- D18, D19: the change description states how many findings each new rule gives over loomyard's tree when every line is taken as new.
- D20: `Review:` `internal/heddleengine/glossary.md` holds the seven lines.
- D1, D16: `Review:` `docs/overview.md` lists the module under its modules and names its packages, and says how a rewrite meets other runs.
- D18, D19: `Review:` `docs/code-comment-conventions.md` names the two mechanical checks in its enforcement section and what they do not see.

## PATTERN changes

- `PATTERN-repo-rewrite` — adds: Rewriting a repository: only through `lym rewrite`; rules in `rewritecore`; one claim per file; a block lands only by `settle`, after its worker's model, effort and skills are read back and, for text, the comments-only proof holds. (test)

## Notes for the plan writer

- The work falls into parts that can be built apart: the two lint findings; the comments-only proof; the module's dividing, claiming and settling; the texts, leads, pilot and spot checks.
  The first two depend on nothing else.
- `internal/reviewtask` with `internal/reviewcli` is the nearest model for `lym rewrite file`, and `lym retro` for a task body from a stencil.
- `PATTERN.md` stands at 12,869 bytes against a headroom line of 15,564, so no entry needs shortening.
