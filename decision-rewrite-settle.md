## Goal

lym rewrite settle: check a worker's block, commit or put it back, and measure it

Takes: The module, the state files, the claims with their tokens, the worker stencil and the anchors of rewrite-divide, and the sizing rule that takes measurements as input.
Today's transcript read behind shuttle's interface already gives each entry's model, token use, tool calls with paths and turn ends; only what it lacks for this part is added.
Delivers: D7: after each accepted block, `settle` recomputes the anchors of the file's pending blocks.
D9: each accepted block's peak context, start context and growth are read from its transcript and stored, and `divide` sizes by them; `status` counts the blocks past their target.
D10: `settle` with `--ended`, its refusal while the worker lives, and checks 1, 3, 4 and 6; the commit by path with its trailer, the empty commit, the restore to `HEAD`, the rejection count and the stuck block; `reopen` with `--agent` and with `--reason`; the rules on dirty files. Check 2, check 5 and the git guard of a lead's subagents come in rewrite-worker-checks. Until check 5 lands, `settle` does not prove that only comments changed, and no session can reach it, since no command files a rewrite task yet.
D15: a block counts as settled by its commit, whatever the state file says; a claim records its session's process, and a claim whose process is gone is settled or released by the next `next`, `settle` or `lead`. Stopping and resuming a live lead, and the attempt number, come in rewrite-file-finish. The commit names that `redo`, `refresh` and `verdict` write are read from rewrite-spot-checks on, and those of `--leave-out` from rewrite-file-finish on.
`status` lists areas and blocks with their state, each measured block's source bytes and peak context, and the open areas.
The fabric additions are general and hold nothing about a rewrite: a code-side commit by path with trailers that may be empty, a restore of paths to a given commit placed with the package's other destructive steps, and a read of the code side's trailer values after a given commit.
Exports: The code-side commit with trailers, the restore of paths and the trailer read of `internal/fabricengine`, called by `settle` and the state read in `internal/rewriteengine` here.
The lookup of a subagent's transcript by a text in its first message, in shuttle's transcript interface, called by `settle` here.
The verbs `settle`, `reopen` and `status`, called by the coordinator and its leads.

## Scope

The part changes these packages:

- internal/gitrepo (about 110 changed lines)
- internal/fabriccore (about 60 changed lines)
- internal/fabricengine (about 200 changed lines)
- cmd/lym (about 10 changed lines)
- internal/shuttleengine (about 60 changed lines)
- internal/shuttleengine/claudeengine (about 160 changed lines)
- internal/rewritecore (about 260 changed lines)
- internal/rewriteengine (about 860 changed lines)
- internal/rewritecli (about 120 changed lines)
- contracts/stencils (about 30 changed lines)

## Decisions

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

### D10 — `settle` accepts or rejects a block and makes its commit

**Decision:** A worker never commits.
When a worker ends, its spawner runs `lym rewrite settle <block>`.
While the transcript shows no turn end and the claim's process lives, `settle` refuses, puts nothing back and counts no rejection.
The refusal names the way forward: wait for Claude Code's completion message.
When that message says the worker failed or was stopped, `settle --ended` skips the refusal,
and the block is pending again with no rejection counted.
Under the rewrite's lock, `settle` runs these checks in order:

1. completeness: the transcript ends in a normal turn end, its last message lists every file of the block as changed or as needing no change, every file was read, and every missing docstring of the block now exists;
2. the transcript check of D8;
3. ownership: the transcript shows writes to the block's files only, and every changed file of the block has an Edit or Write call;
4. the language row's formatter over the block's files that were clean under it before the block;
   a Rust file that declares a module kept in another file is left out, since rustfmt follows it and rewrites that file too,
   so no file but the block's own changes;
5. the proof of D11;
6. for a hub whose row takes the comment lint, `lint-comments` against the merge base with the parent, counting only findings at the block's own comments.

In the transcript a read is a Read call and a write is an Edit or Write call; a shell command counts as neither.
The worker prompt requires Read for every file of the block, and Edit or Write for every change.

A block that passes is committed alone, by path, through `internal/fabricengine`.
The commit's trailer names the rewrite and the block, and a block with nothing to change gets an empty commit.
Fabric gains a code-side commit by path that carries trailers and may be empty, since its trailer commit writes them on the records side only.
A block that fails has its files put back to `HEAD`, and is pending again with the reasons added to its next prompt.
After two rejections it is stuck.
On the operator's word the coordinator then runs `lym rewrite reopen <block>`, which gives it one more attempt,
with `--agent <spec>` on another model for that block alone, or it leaves the area out (D17).
`lym rewrite reopen <block> --reason <text>` also makes a settled block pending again, as after a red gate (D14), with the reason in its next prompt.

`next` refuses a block with a file that is already dirty.
A write outside the block's files also puts that file back when no claim holds it.
When a claim does, `settle` leaves the file alone, and that claim's own settle judges it.
A dirty file no transcript explains is never restored: `settle` reports it, and the area cannot close until the coordinator has dealt with it.

A lead's launch carries a guard that refuses, inside its subagents, every git command that writes the worktree, the index or a ref.
It is a row of `internal/shellguard`'s table on a switch that only a lead's launch sets, and every engine renders it.
A row's patterns combine by AND over the hook payload, so one pattern matches a subagent's `agent_id` key and another the git write.

**Bound:** `settle` discards only uncommitted changes, only in files that were clean at the claim or that the transcript shows the worker wrote.
A write by another worker into a file a live block holds is not traced to its writer.
The proof still holds for that file, and a changed comment outside the block's anchors fails it.
`settle --ended` rests on the spawner's word; a false one puts the running worker's files back.
The transcript of a released claim explains nothing, so what that worker writes later is reported as unexplained, and `next` refuses the block while it is dirty.
`reopen` discards nothing.
The git guard covers neither the coordinator's own workers nor a lead's own main session.
Their prompts forbid git commands that write, and few of them run at once.

**Rationale:** One committer under a lock avoids the clash of many agents on git's index.
Without the completeness check a worker that stopped after three of forty files would pass every other check.
lym's transcript audit already takes write paths from Write, Edit and NotebookEdit calls only, and keeps Bash commands as raw text.

### D15 — State is on disk, and a restart loses at most the running blocks

**Decision:** Settings, areas, blocks, claims, measurements, checks, raised items and the approval live under `_lym/rewrite/`,
written through `internal/state` and committed to the records branch by the rewrite's own verbs when an area closes, at an approval and at `finish`.
Like a run's discussion and usage files, they stay on the run's own records branch and its archive tag.
On a read, a block counts as settled when a commit after `start` carries this rewrite's id and the block's, whatever the state file says,
unless a later commit of `redo`, `refresh`, `verdict` or `reopen` names the block as reopened, or a later `--leave-out` commit names it as left out.

A claim records the process of the session whose subagent holds it, and an area records its lead's strand.
When a claim's process is gone, the next `next`, `settle` or `lead` call first tries to settle the claim.
A claim whose transcript fails the completeness check has its files put back and is pending again, with no rejection counted.

`lym rewrite lead <area>` on an area whose lead is still live stops that session through shuttle first,
then settles or releases its claims and resumes the same session.
The resume stays on the account the lead's run directory records while that number is registered.
A usage limit there is met inside the run.
Where the worktree's account setting is auto, shuttle moves the session to another account that is free;
otherwise the run waits the limit out.
The coordinator does nothing about a spent account.

The lead's role name and output file hold the area and its attempt.
A continuation of a lead that has not reported keeps the attempt.
`lead` on an area with pending blocks whose current attempt has its report raises the attempt and starts a fresh lead,
whether `refresh`, `reopen` or `redo` made the blocks pending.
The attempt must rise there because shuttle refuses a spec whose output file already exists.

A pause that covers the run stops the coordinator's session, and its `lead` calls end with it.
It leaves a lead's pane, and interrupts the lead only in a running turn; such a lead is told to carry on when the pause ends.
A lead whose turn has ended while its workers run gets neither, and its workers go on.
After any resume, and whenever a `lead` call ends without the lead's report,
the coordinator's first step is `lym rewrite status`, then `lead` for each area it lists as open.
As above, that call stops a lead that is still live and resumes it.
A worker running at that point loses its unsettled block, which is pending again with no rejection counted.

**Rationale:** Subagents live in their session's process, so a dead process proves the worker is dead.
The commit is the one durable fact of a settled block; a crash between commit and state write must not redo or lose it.
A coordinator that dies takes its `lead` calls with it while the leads' panes live on, and a second lead on the same area would break D7.
The records main branch of this hub tracks only config and `shed` files after every landing so far, so other `_lym` subtrees do not reach it.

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

- D4, D7, D9: table tests (tier0) over the dividing and claiming rules show that every file has one area and that no two claims share a file.
  They also show that blocks stay within target for given measurements, that an oversized file stands alone, that one odd small block does not change the size, and that `next` keeps to the worker limit.
- D10: a flow over a real git worktree (tier1) settles a good block into one commit with its trailer.
  It rejects a block with a file its worker never finished, and one whose worker wrote a file outside the block.
  It shows that rejected files are back at `HEAD`, that another claim's unsaved work is untouched, and that an unexplained dirty file is reported and kept.
- D15: the D10 flow also stops after the commit and before the state write, and shows that the block counts as settled.
  A claim whose process is gone is settled from a complete transcript and released from an incomplete one.
