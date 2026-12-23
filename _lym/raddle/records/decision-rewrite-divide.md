## Goal

lym rewrite: settings, dividing a repository into areas and blocks, the pilot approval, next and lead

Takes: Nothing from another part. The scope is the decision record's D1, D4, D5, D6, D7, D9 and D12, less the clauses the delivers text leaves to later parts.
Two interfaces are fixed here for the parts after it. A rewrite task's worktree is known by one fixed mark line in the run's decision record, a constant of `internal/rewritecore` that this part reads and that the body stencil of rewrite-file-finish writes; the tests of this part write the line themselves. Settings, areas, blocks, claims, measurements and the approval are typed state files under `_lym/rewrite/`, written through `internal/state` under one lock, with the directory's name in `internal/lymdirs`.
No command files a rewrite task before rewrite-file-finish lands, so no session can start a half-built rewrite.
Delivers: D1: the module `rewrite` with its three packages, the refusal outside a rewrite worktree, and the verbs `start`, `set`, `divide`, `approve`, `next` and `lead`; every other verb comes with the part that builds its decision.
D4: the lead as a session started by `lym rewrite lead <area>` in process through the shuttle runner, with its role name, output file, closing report, deadline and strand on the area, and an entry in the parity table; the lead limit and the worker limit, counted under the lock; the worker and lead stencils. The verb refuses an area whose lead is live; stopping and resuming that lead comes in rewrite-file-finish. The checker comes in rewrite-spot-checks.
D5: whole, with the config module and its Guard keys. The refusals of `start` and `set` that rest on the coordinator's transcript and plugins, and the refusal of another engine, are D8's and come in rewrite-worker-checks.
D6: whole.
D7: areas, blocks, anchors, the split of large files and the rule that one file has one claim. `settle`'s recomputation of anchors comes in rewrite-settle.
D9: the sizing rule, with the starting values and with measurements as its input. Reading them from transcripts comes in rewrite-settle, so until then every size rests on the starting values.
D12: `divide --pilot`, `approve` with the commit of the state to the records branch, the lapse of an approval, and the refusals of `lead` and a non-pilot `next`. `checklist`, `redo --pilot`, the projection in `status` and the refusals of `sample` and `verdict` come in rewrite-spot-checks, and the refusal of `finish` in rewrite-file-finish.
`next` prints one Agent call per block with the model and effort the block's settings name, a description and a prompt that carries the claim's token; the Skill calls in that prompt come in rewrite-worker-checks.
`internal/commentproof` splits a source file into code tokens and comments with their anchors for each comment kind of the language table, with one registry entry per kind and a test that fails on a missing one. Its grammars are imported in this repository, since quarry keeps its own parser internal, and each package that comes to link them gets its row in the link guard's list in `cmd/lym`. The comparison of two versions comes in rewrite-worker-checks.
Exports: The comment kind of a language row, read by `internal/commentproof` here.
The splitter and anchors of `internal/commentproof`, called by `divide` in `internal/rewriteengine` here.
The dividing, sizing, claiming and approval rules of `internal/rewritecore`, called by `internal/rewriteengine` here.
The state files under `_lym/rewrite/`, written and read by the verbs here.
The verbs `start`, `set`, `divide`, `approve`, `next` and `lead`, called by the coordinator's session and its leads.

## Scope

The part changes these packages:

- internal/langtable (about 90 changed lines)
- internal/commentproof (about 680 changed lines)
- internal/rewritecore (about 1400 changed lines)
- internal/rewriteengine (about 1140 changed lines)
- internal/rewritecli (about 520 changed lines)
- contracts/stencils (about 170 changed lines)
- internal/configreg (about 30 changed lines)
- internal/lymdirs (about 5 changed lines)
- cmd/lym (about 40 changed lines)
- internal/shuttleparity (about 40 changed lines)

## Decisions

### D1 — A new module, `lym rewrite`

**Decision:** The function is a cobra module `rewrite` with three packages:
`internal/rewritecore` (new) holds the rules as pure functions,
`internal/rewriteengine` (new) holds reads and effects,
and `internal/rewritecli` (new) holds the verbs.
The verbs are `file`, `spec`, `start`, `set`, `checklist`, `divide`, `approve`, `lead`, `next`, `settle`, `reopen`, `raise`, `sample`, `verdict`, `redo`, `green`, `refresh`, `status` and `finish`.
Every verb but `file` and `spec` works only in the worktree of a rewrite task and refuses elsewhere, naming `lym rewrite file`.

**Rationale:** The work is one concern with its own state, and the rules of dividing, claiming and accepting are testable without git or an LLM.

### D4 — Roles: coordinator, lead, worker, checker

**Decision:**

- The coordinator is the sampler session.
- A lead is a session of its own in its own pane, started by `lym rewrite lead <area>`.
  The verb renders the lead's prompt and runs it in process through the shuttle runner that `lym shuttle run` uses.
  A lead takes one area, writes a short closing report as its output file, and ends; a fresh lead takes the next area.
- A worker is a fresh subagent of a lead, or of the coordinator for pilot blocks, and takes one block.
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
The spot-check numbers are the exception: `run_settings` cannot set them.
Those are the sampling share, the least number of blocks and the error limit.
`lym rewrite start` copies the resolved values into the rewrite's settings file, and from then on only that file is read.
`lym rewrite set <key>=<value>` changes it, and `lym rewrite set agent=<spec>` sets every kind of work at once.
The settings hold, for each kind of work, the model spec, the context target and the skills.
They also hold the lead and checker model specs, the limits of D4, the area size, the anchors per block of a split file,
include and exclude patterns and the spot-check numbers.

`start` leaves out generated files, the language row's fixture directories and files a Go embed directive names, and lists them.
Which of those to take in, and which other files are prompts a program reads, the coordinator settles with the operator.

A changed setting never touches settled or claimed blocks.
The next `divide` replans the unclaimed blocks it affects.
An area with a settled or claimed block keeps its files, and a block id is never used twice.

**Bound:** `set` opens every one of these settings during the run, the spot-check numbers included.
A change of a setting D12 lists lapses the approval.
Until the operator renews it, D12 stops new work, spot checks and `finish`.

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

The 5-line limit is a setting.
Comments inside functions count by their block's length like docstrings.
Missing docstrings are found with quarry, which lists each symbol with its start and its doc text.
A test function never counts as missing one, since `scribe:code-quality` gives it none.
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
  A source file can stand in two blocks, one per docstring kind.
- `next` never hands out a block while another claimed block holds one of its files.
- Each comment is addressed by its anchor: a code token's index, whether the comment has its own line, and its order among the comments of that sort there.
  The token is the next one for a comment on its own line, and the first one of its line for an end-of-line comment.
  A comment after the last token is anchored to the end of the file.
  A block's docstring work is a list of anchors.
  After each accepted block `settle` recomputes the anchors of the file's pending blocks.
- A file above the target is a block alone.
  A source file with more than 40 anchors of one kind is split into blocks of at most 40, which run one after another; the number is a setting.
  D9 says how such a block is sized.

**Rationale:** The operator wants Haiku on short docstrings and Sonnet on longer ones, and most source files hold both.
Two passes that never overlap keep that choice and still give a file one editor at a time.
An anchor's token holds through every pass because the code does not change,
and it stays the same when an end-of-line comment moves above its line, as scribe asks.
The order at a token does shift when a comment there is added, removed or moved, which is why `settle` recomputes it.
`refresh` is the one step that changes code, and D16 replans what it touches.

### D9 — Block size comes from measured peak context

**Decision:** A worker's peak context is the largest sum of input, cache read and cache write tokens of any one request in its transcript.
Its start context is that sum at the first request after its last skill load.
Its growth is peak minus start, divided by the bytes of the block's whole files, also when the block holds only some of a file's anchors.
For each kind and model lym uses the 90th percentile of growth and of start context, over accepted blocks of at least 10 KB.
A block is filled until start context plus bytes times growth reaches the kind's target.
Before any measurement, growth is 1.25 tokens per byte and start context is 20,000.
Every `divide` uses the measurements so far, so running it after the pilot recalibrates what is still pending.
A block that passes its target settles all the same, and `status` counts it.

A block of a split file has the predicted peak of the whole file, since its worker reads the whole file.
Splitting therefore bounds the comments one worker writes and not its context, and such a block is left out of the measurements.
A file whose predicted peak alone passes the target of `docstring_short` gives its short docstrings to the model of `docstring_long`.
A file that passes that target too runs all the same, and `divide` lists it.

**Rationale:** The earlier pilot workers got 200 KB of source and peaked at up to 269,342 tokens, about 1.25 tokens per byte above the assumed start context.
The percentile and the 10 KB floor keep one odd block from shrinking all later ones.
Haiku 5.5 costs five times as much per token when a prompt passes 100,000 tokens (platform.claude.com pricing page), so 75,000 leaves room.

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
- D4, D7, D9: table tests (tier0) over the dividing and claiming rules show that every file has one area and that no two claims share a file.
  They also show that blocks stay within target for given measurements, that an oversized file stands alone, that one odd small block does not change the size, and that `next` keeps to the worker limit.
- D6: a tier0 row shows a file with short, long and missing docstrings divided into the right kinds under a given limit, and a test function without a docstring left alone.
