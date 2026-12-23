## Goal

lym rewrite file and finish: file the task, print the coordinator's spec, restart a lead and close the rewrite

Takes: The mark line that names a rewrite worktree and the lead's launch from rewrite-divide, claims and `status` from rewrite-settle, the proof from rewrite-worker-checks, and area passes, `redo` and `refresh` from rewrite-spot-checks.
Delivers: D1: the verbs `file` and `spec`, which work outside a rewrite worktree, and the module's lines in `docs/overview.md`.
D2: whole. The body stencil writes the mark line of rewrite-divide.
D3: whole. The spec also says that the printed Agent call wins over the standing passage on subagent effort, as D8 asks.
D4 and D15: `lead` on an area with a live lead stops that session, settles or releases its claims and resumes it; a resume stays on the lead's account; the area's attempt number; the coordinator's steps after a resume, in the spec.
D14: `green`, `raise` with `--answer`, and the worker prompt's line that names `raise`.
D15 also: the state commit at `finish`.
D16: the spec's order of steps, and how a rewrite meets other runs in `docs/overview.md`.
D17: whole, with `--leave-out`, the refusal of `finish` without a valid approval that D12 asks for, and the new refusal of `lym loom sampler-done`.
D18: whole.
The entry PATTERN-repo-rewrite in `PATTERN.md` with its background file.
The live trial in the sandbox hub `lyt` is the operator's to run, once this part is built and before it lands.
Exports: The read that says whether a worktree's rewrite is started and has a valid pass, in `internal/rewriteengine`, called by `sampler-done` in `internal/loomcli` here.
The verbs `file`, called by the operator or the hub orch, and `spec`, `green`, `raise` and `finish`, called by the coordinator and its workers.

## Scope

The part changes these packages:

- internal/rewritecore (about 160 changed lines)
- internal/rewriteengine (about 760 changed lines)
- internal/rewritecli (about 330 changed lines)
- internal/loomcli (about 90 changed lines)
- contracts/stencils (about 60 changed lines)
- contracts/specs (about 270 changed lines)
- internal/heddleengine (about 10 changed lines)
- docs (about 60 changed lines)
- pattern (about 35 changed lines)

## Decisions

### D1 — A new module, `lym rewrite`

**Decision:** The function is a cobra module `rewrite` with three packages:
`internal/rewritecore` (new) holds the rules as pure functions,
`internal/rewriteengine` (new) holds reads and effects,
and `internal/rewritecli` (new) holds the verbs.
The verbs are `file`, `spec`, `start`, `set`, `checklist`, `divide`, `approve`, `lead`, `next`, `settle`, `reopen`, `raise`, `sample`, `verdict`, `redo`, `green`, `refresh`, `status` and `finish`.
Every verb but `file` and `spec` works only in the worktree of a rewrite task and refuses elsewhere, naming `lym rewrite file`.

**Rationale:** The work is one concern with its own state, and the rules of dividing, claiming and accepting are testable without git or an LLM.

### D2 — `lym rewrite file` files one draft sampler task

**Decision:** The verb files one task, and passes `--slug`, `--project` and `--depends-on` through to the board.
The task has recipe `sampler`, `run_settings` with `sampler.code_review` false and `sampler.agent` `opus[high]`, and a body from a stencil.
It stays a draft: the verb never releases.
It sets the caller's strand name on the board config, so the board's own guard refuses a run's agent.
It refuses a slug the board holds.

**Rationale:** `run_settings` accepts both sampler keys for one task today, and false is also `sampler.code_review`'s default.

### D3 — The coordinator's instructions are a spec, and the task body points to it

**Decision:** `lym rewrite spec` prints the coordinator's instructions, a shipped spec under `contracts/specs/`.
The body stencil states the goal and tells the session to run `lym rewrite spec` and follow it.
The sampler stencil does not change.
The spec states that the rewrite's scope is wider than scribe's rule for an ordinary change,
and that the pilot's approval and every change of model come from the operator, never from the parent alone.
It also states that the coordinator edits no repository file:
its one direct change is to a dirty file no worker explains, on the operator's word.
It may commit such a file only inside the rewrite's scope and only when the file passes the proof of D11;
it restores any other.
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

### D14 — The gate runs before `finish`, and doubts about the code are raised

**Decision:** When every area is settled or left out and no worker runs, the coordinator runs `lym gate test` over the changed packages.
`lym rewrite green` records a green result with the commit the gate ran on, and refuses while a claim is live.
The gate runs again when a later commit moves `HEAD`.
A red gate's failure goes back to the block that caused it with `lym rewrite reopen <block> --reason <text>`.

A worker that finds a comment the code contradicts reports it with `lym rewrite raise`, and never changes code.
`raise --answer <item> <text>` records the operator's answer to a raised item, and a later answer replaces it.
The coordinator files what the operator wants kept as board notes.

**Bound:** `green` rests on the coordinator's word.
A false one lets `finish` pass on a red tree and nothing more, since Finalize's gate judges the whole result.

**Rationale:** Workers share one worktree, so a gate that runs while others edit judges a half-changed tree.
A comment change can still break a test, such as one that reads the source text.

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

### D17 — `finish` closes the rewrite, and `sampler-done` waits for it

**Decision:** `lym rewrite finish` passes when all of these hold:

- every block is settled or left out, and every area not left out has passed its check;
- no file is dirty, and no claim or lead is live;
- a green gate is recorded at `HEAD`;
- every raised item has a recorded answer;
- the proof of D11 holds over every file changed from the merge base with the parent to `HEAD`, and no changed file is outside the rewrite's scope.

A file with a settled block counts as in scope, whatever pattern is set later.
The pass is bound to that `HEAD` and lapses when `HEAD` moves.
`finish --leave-out <area> --reason <text>` drops an area on the operator's word:
its files go back to their base in a commit that names its blocks as left out, and the reason goes into the closing summary.
It takes effect when it is run, also while `finish` itself does not yet pass.
It refuses while the area has a live claim or lead.
`lym loom sampler-done` refuses in a worktree whose rewrite is started and has no valid pass, and names `lym rewrite finish`.
Describe, PR-Review and Finalize run as in any sampler run.

**Bound:** `--leave-out` skips the work and checks of the named area alone, and leaves none of its changes in the diff.
The commit it makes moves `HEAD`, so the gate runs again after it.
The gate condition rests on the coordinator's word, as `green` does.
The Sampler-Session row still runs lym's format step after the pass, over the files the rewrite changed.
Where the hub's `gate.unused_imports.remove` is true, the step first removes unused imports from them.
It then formats them, unless the hub's `gate.format` is false.
A formatter keeps behavior, but an import removal is a code change, checked by one build and no test run.
Both fall outside the proof of D11.
Finalize's gate judges the result, but it may carry over a pass of the tree before the step,
so that build can be the only check of an import removal.

**Rationale:** Without this a rewrite could land half done.
The earlier rewrite changed 3,255 files and passed the later rows without a size stop.

### D18 — New glossary terms

**Decision:** These lines are added to `internal/heddleengine/glossary.md`:

- **rewrite**: a run that brings a whole repository's docstrings, comments and doc files to changed writing rules, filed by `lym rewrite file`. Never: cleanup, migration, campaign.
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

- A run that stands past its waiting rows when the rewrite lands still meets the conflicts at its own landing.

## Acceptance criteria

- D2: a flow (tier1) shows that `file` makes one draft with the recipe and `run_settings` stated, and that a run agent's strand is refused.
- D3: `Review:` the coordinator spec states the order pilot, approval, leads, spot checks, refresh, finish; the wider scope than scribe's ordinary rule; that no code changes; and that approval is the operator's.
- D14, D17: a flow (tier1) shows that `finish` refuses on an unsettled block, on a missing or outdated green gate and on a changed code token,
  that its pass lapses with a new commit, and that `sampler-done` refuses without a valid pass.
  `sampler-done` in an ordinary sampler run is unchanged.
- D4, D15: a tmux test (tier2) with a stand-in provider shows that `lead` on an area with a live lead leaves one live session for it.
- D8, D9: one live trial on a small repository in the sandbox hub `lyt`, which this hub's `creel.sandbox_hubs` lists, runs a pilot of one Haiku and one Sonnet block.
  The operator runs it, since `lym sandbox` has no row for these verbs; the trial's sessions run in that hub alone.
  The operator starts them from a shell with the build of the change first on its PATH,
  and `lym rewrite spec` answering in the coordinator's session shows that the session reaches that build.
  The commands are `lym rewrite file` and the task's release and start on the board,
  then in its session `lym rewrite start`, `divide`, `divide --pilot`, `next`, `settle` and `status`.
  The change description records each worker's model, effort, loaded skills, source bytes and peak context as `lym rewrite status` prints them from the transcripts.
- D18: `Review:` `internal/heddleengine/glossary.md` holds the six lines.
- D1, D16: `Review:` `docs/overview.md` lists the module under its modules and names its packages, and says how a rewrite meets other runs.

## PATTERN changes

- `PATTERN-repo-rewrite` — adds: Rewriting a repository's text: only through `lym rewrite`; rules in `rewritecore`; one claim per file; a block lands only by `settle`, after its worker's model, effort and skills are read back and the comments-only proof holds. (test)
