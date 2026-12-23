## Goal

Check each rewrite worker's model, effort and skills, and prove that only comments changed

Takes: The splitter, anchors and kind registry of `internal/commentproof` and the lead's launch from rewrite-divide, and `settle` with its ordered checks and transcript lookup from rewrite-settle.
Delivers: D8: whole, but for the checks of `verdict` on checkers, which come in rewrite-spot-checks, and the coordinator spec's sentence that the printed Agent call wins, which comes in rewrite-file-finish. This covers the marker for the Skill calls and its wording in the Claude engine package, the ban on nested subagents, the lead's launch with its own sentences on subagent effort and skills, the skills a lead loads and the stop of a lead that did not load them, the refusals of `start` and `set` on the coordinator's skills and plugins, and the refusal of another engine.
D10: check 2 calls D8's rules and check 5 calls D11's proof, in the order D10 gives; the git guard inside a lead's subagents, as a row of the shell guard's table on a switch that only a lead's launch sets, rendered by both engines.
D11: whole, with the proof of doc files; the proof over the whole branch that `finish` runs comes in rewrite-file-finish.
`status` also prints each worker's model, effort and loaded skills as the transcript shows them.
Whether a Codex hook's payload carries `agent_id` stays unverified, as the record's constraint says, and no lead starts there.
Exports: The effort, Skill results and API error mark of a transcript entry in shuttle's transcript interface, called by check 2 of `settle` here.
The launch-spec field that replaces the standing subagent sentences and turns the git guard on, set by the lead's launch in `internal/rewriteengine` here.
The proof of `internal/commentproof` for source files and doc files, called by check 5 of `settle` here.

## Scope

The part changes these packages:

- internal/shuttleengine (about 90 changed lines)
- internal/shuttleengine/claudeengine (about 330 changed lines)
- internal/shuttleengine/codexengine (about 70 changed lines)
- internal/shellguard (about 60 changed lines)
- internal/shuttleparity (about 10 changed lines)
- internal/commentproof (about 760 changed lines)
- internal/rewritecore (about 130 changed lines)
- internal/rewriteengine (about 260 changed lines)
- contracts/stencils (about 50 changed lines)

## Decisions

### D8 — Model, effort and skills are explicit, and read back from the transcript

**Decision:** `lym rewrite next` prints one ready Agent call per block: model, effort, description and prompt.
The prompt's first instruction is one Skill call for each of the kind's skills.
The worker and checker stencils hold only a marker for that text; it is wording of the Claude engine package, filled in when lym renders the prompt.
The prompt also forbids the worker to spawn a subagent.
The spawner passes those values as printed.
A lead's launch replaces the standing sentences on subagent effort and skills with one that says so.
The coordinator's launch keeps the standing passage that sets a subagent's effort by model,
so its spec names that passage and says the printed Agent call wins over it for a rewrite's workers and checkers.

`settle` finds the worker's transcript by the claim token in its first message and rejects the block unless:

- every assistant message ran on the model the block names, after the model registry resolves the alias;
- every assistant message carries the block's effort;
- every skill of the kind has a successful Skill result, before the first edit where there is one;
- the worker made no Agent call, since a nested subagent's skills and effort would go unread.

An assistant entry that carries `isApiErrorMessage` is left out of the first two checks.
Claude Code writes such an entry itself, with model `<synthetic>` and no effort,
as this machine's subagent transcripts of Claude Code 2.1.334 show for a usage limit.

A kind's skills are `scribe:prose` for doc files.
The two docstring kinds add `scribe:code-quality` and the hub's `language.skills`.
A kind with no skills is refused.
A lead loads every skill any kind of the rewrite uses, since lym turns a plugin on only in a session that preloads one of its skills.
`lym rewrite lead` stops a lead whose transcript, read whole, does not show those skills loaded.
`start` refuses until the coordinator's transcript shows its role's skills loaded.
The coordinator's plugins are fixed when its session starts, and it spawns the pilot workers itself.
`start` and `set` therefore refuse a kind's skill whose plugin that session does not have on.
The way forward inside the session is a skill of a plugin that is on:
`start` takes `<key>=<value>` arguments as `set` does, so the kind's skills can be named before a settings file exists.
A skill of another plugin needs the sampler role's skills changed by the hub orch or the operator from the prime, before a task starts,
and the refusal says so.
Checkers load the skills of the kind they check, and `verdict` applies the same checks to them.

The module runs on Claude alone.
On another engine `start` and `lead` refuse and name the setting that chooses Claude.

**Rationale:** The first 502 workers of the earlier run loaded no skill, and Haiku ran at xhigh.
Skill calls by a subagent are recorded: transcripts on this machine show general-purpose subagents loading `scribe:prose` and other plugin skills with a `success` result.
The same transcripts carry `message.model` and `effort` on each assistant entry (Claude Code 2.1.357).
A resumed lead skips the load turn, so its check reads the whole transcript.
Codex gives no model choice per subagent in lym, and its transcripts are not read.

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

### D11 — The comments-only proof compares code, by language

**Decision:** A package `internal/commentproof` (new) splits a source file into its code token stream and its comments with their anchors.
Two versions pass when their code streams are equal and the comments outside the block's anchors are unchanged.
Those are compared in sequence, by text and token and not by their order at a token, which the block's own edits shift.
A comment the old version does not have is allowed only at a token the block has an anchor at.
The language table gets a comment kind per row, and the package holds one registry entry per kind.

| Kind | Reader | Compared as code |
|---|---|---|
| `go` | the standard library's scanner | directives, build constraints, cgo preambles, example `Output` comments, the generated-file marker |
| `csharp` | tree-sitter | preprocessor lines, the auto-generated marker |
| `python` | tree-sitter | shebang and encoding lines; comments opening with `type:`, `mypy:`, `pyright:`, `noqa`, `flake8:`, `ruff:`, `pylint:`, `pragma:`, `fmt:`, `yapf:` or `isort:`; doctest examples in docstrings |
| `typescript` | tree-sitter | triple-slash directives; `@ts-ignore`, `@ts-expect-error`, `@ts-nocheck`, `@ts-check`; `@jsx`, `@jsxFrag`, `@jsxImportSource`, `@jsxRuntime`; comments opening with `eslint-`, `prettier-ignore`, `biome-ignore`, `v8 ignore` or `istanbul ignore`; block comments opening with `eslint`, `global` or `exported`; `@format`, `@prettier`; `@vitest-environment`; `@__PURE__`, `#__PURE__`, `@__NO_SIDE_EFFECTS__`; `webpack` magic comments and `@vite-ignore` |
| `rust` | tree-sitter | code blocks inside doc comments, which run as tests |
| `none` | none | every source file is refused, so a rewrite there covers doc files only |

A Python docstring, the string that opens a module, class or function body, counts as a comment.
A file that does not parse, before or after, fails the proof.

A doc file has a proof of its own, over the change:

- its metadata block and its template markers are unchanged;
- a relative link that resolved before still resolves, and a link the block added resolves;
- a heading that another tracked doc links to keeps its anchor.

**Bound:** The proof does not see code that reads its own docstrings at run time, nor whether a comment is true.
The gate and the spot checks cover those.
Nor does it see a tool comment outside the table's lists; that is left to the gate.

**Rationale:** A check on line prefixes cannot tell a comment from a line inside a raw string.
The tree-sitter grammars for these languages are already in `go.mod` through quarry, and lym already links them with cgo, so using them adds no module.
Quarry's own interface gives docstring text but no span.
The TypeScript list follows the documentation of TypeScript (typescriptlang.org, triple-slash directives and tsconfig reference),
ESLint (eslint.org, configure rules), Vitest (vitest.dev, environment and coverage), Prettier (prettier.io, ignore and options),
Rollup (rollupjs.org, `treeshake.annotations`) and webpack (webpack.js.org, module methods).
The Python list follows that of mypy, Ruff, Flake8, coverage.py, Black, isort and Pylint, and Python's `doctest` page.
`biome-ignore`, `@vite-ignore` and `pyright:` are listed without a page that confirms them, since none of the three opens an ordinary comment.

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

- D8: a table test (tier0) over recorded worker transcripts rejects a wrong model, a wrong effort, a missing skill, a skill loaded after the first edit and an Agent call.
  It accepts a right one, and one that holds an API error entry and then goes on.
  It reads the peak context of each and compares it with a literal.
- D10: a flow over a real git worktree (tier1) settles a good block into one commit with its trailer.
  It rejects a block with a file its worker never finished, and one whose worker wrote a file outside the block.
  It shows that rejected files are back at `HEAD`, that another claim's unsaved work is untouched, and that an unexplained dirty file is reported and kept.
- D11: one table test (tier0) over every language kind but `none` passes a comment-only change and an end-of-line comment moved above its line.
  Its `none` row refuses a source file.
  It fails a changed token, a changed directive, a comment-like line inside a string and a changed comment outside the anchors.
  The registry test fails on a kind with no entry.
