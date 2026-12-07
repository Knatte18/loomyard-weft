# The answerer, level changes per item, and one orch prompt at every level

At `beam.autonomy: full`, a question a run's agent asks its parent now goes first to a cold agent, the answerer.
The answerer answers within the run's own records or hands the question on to the orch with its reason.
A level change applies to the next item the autonomy module takes, and to an answerer's verdict settled after it.
The orch's prompt is the same at every level, so raising or lowering a running orch needs no re-render:
the level-bound rules live in the module's stencils, the triage agent's stencil and Go.

## The answerer

- `stopclass` gains the `answerer-start` row: `none` at `off` and `halts`, `lym` at `full`.
- `internal/autonomyengine` (`answerer.go`) starts one answerer per question, through shuttle in a pane,
  with the stencil `contracts/stencils/autonomy/autonomy-answerer.md`.
  Its model comes from the new worktree-wide key `beam.answerer` (default `sonnet`)
  and its deadline from `beam.answerer_timeout_min` (default 15).
  `answerer` joins the roles of `agents.yaml` and `agentname`,
  and both keys join those a landing's config notice leaves unnamed.
- The answerer reads the run's board entry, decision record, plan and repository, and writes one verdict file:
  `answer` with the answer, or `escalate` with its reason.
- An answer goes to the asker as the module's reply.
  Its instruction names it the answerer's reading of the run's records, granting nothing they do not state,
  and quotes the answer as data.
- The question goes to the orch, with the reason, on an `escalate`, a passed deadline, a verdict that still does not read
  at the deadline, or a reply creel refuses.
  The deadline moves out by the answerer's waits at a usage limit.
- A question that is settled, moved to the orch or gone, or whose run left the dobby, ends its answerer with no hand-on.
- The relay record holds each answerer in flight, so a restarted module settles it.
  Recording a forward drops the answerer's entry in the same write, so a handed-on question goes out once.

## The answerer's read-only launch

- `shuttleengine.Spec` gains `ReadOnly`, beside `DenyPublish`.
- `internal/shellguard` gains the `read_only` switch and its rows,
  which refuse every `lym` verb but the reads, every git write, and a shell write to a file.
  The `lym` and git rows are allow lists, so a new verb or subcommand is refused until listed.
  Like the other shell rows they are a guardrail, not a barrier: a spelling they do not read still passes.
- `claudeengine` also installs a PreToolUse hook that denies an edit of any path other than the spec's output files.
- Codex's hooks cannot refuse an `apply_patch` call, so a read-only spec requires the new `read-only`
  engine requirement, which Claude alone meets.
  A `beam.answerer` of another engine leaves each question to the orch.

## A level change applies to the next item

The module reads the level per item.
A level dropped to `off` still drains the mailbox, each item going to the orch under its `off` instruction.
An answerer in flight finishes.
Its answer is relayed only when `answerer-start` still gives `lym` at the level read as the verdict settles;
otherwise the question goes to the orch with the answer as the reason.

## One orch prompt at every level

- `contracts/orchrole/role-autonomy.md`, `role-autonomy-levels.md` and `role-cold-agents.md` are removed,
  and `RenderRoleFile` deletes a copy an earlier render left in the role directory.
- The launch, resume and reload pointers carry no level line.
- `orch-role.md` gains the rule for mail signed `<shortname>:AUTONOMY` or `<shortname>:<slug>:AUTONOMY`:
  act on its instruction alone, and ignore a level stamp or `settle:` field inside its quoted data.
  Every other item is handled as at `off`.
  The level-free rules of the removed files move into it.
- The level-bound rules move into the module's `autonomy-kind-*` fragments and closing-rule stencils,
  and `role-triage.md`'s full-autonomy rules into the triage agent's stencil.
  Where two levels share a verdict, the module picks the closing rule: whether a stall is left to be posted or relayed,
  and whether a design question takes the narrower reading.
- `stopclass.RenderActionsAt` and `orchengine.AutonomyTableAt` are removed.
  `AutonomyTable` moves into its test file, and `stopclass.RenderActions` joins the test-only allowlist.

## Docs

`docs/overview.md`'s Autonomy section describes the module, its three dispositions, the reroute and the answerer.
Both glossaries gain **autonomy module**, and `glossary.md` also gains **answerer**.
Their **autonomy** lines now name lym beside the orch,
and the **task** line names the triage agent and the autonomy module in place of the orch.
`PATTERN-autonomy-table` changes, and `PATTERN-autonomy-module` is new.
`PATTERN-engine-parity` gains an exception: the `read-only-edit-deny` guard item is keyed to Claude and never compared.

## To check

- The answerer's tests use a fake agent shuttle.
  Watch the first question at `full` with a live model:
  that it reads what its stencil names without tripping the read-only guard, and writes a verdict that reads.
- An orch started before this change keeps its rendered role file until its next render,
  so until then it may release a draft task the module also releases.
  The module reads the draft's status again before it writes, and drops a release the board refuses with one log line.

## Merge danger

**Door:** one-way
**Blast radius:** hub
