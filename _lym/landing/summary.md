# The answerer, level changes per item, and one orch prompt at every level

At `beam.autonomy: full`, a question a run's agent asks its parent now goes first to a cold agent, the answerer.
The answerer answers within the run's own records or hands the question on to the orch with its reason.
A level change now applies to the next item the autonomy module takes, and to an answerer's verdict settled after it.
The orch's prompt is the same at every level: the level-bound rules live in the module's stencils and in Go,
and the orch acts on the module's mail.

## The answerer

- `stopclass` gains the `answerer-start` row: `none` at `off` and `halts`, `lym` at `full`.
- `internal/autonomyengine` (`answerer.go`) starts one answerer per question it takes from its mailbox,
  where `answerer-start` gives `lym` at the run's level.
  The answerer runs through shuttle in a pane, with the stencil `contracts/stencils/autonomy/autonomy-answerer.md`.
  Its model comes from the new worktree-wide key `beam.answerer` (`sonnet`),
  and its deadline from `beam.answerer_timeout_min` (15), both read from the dobby's own `beam.yaml` at each start.
- The answerer reads the run's board entry, decision record and `Added after Discussion` entries, plan and repository.
  It writes one verdict file: `answer` with the answer, or `escalate` with its reason.
- The relay record keeps each answerer in flight, so a restarted module settles it, and the module marks its question held.
  A chase line naming a question an answerer works on adds no item.
- Each tick reads the verdicts, mirroring the piecer's settle:
  - An answer goes to the asker as the module's reply.
    Its instruction (`autonomy-reply-answerer`) names the answer as the answerer's reading of the run's records,
    granting nothing the entry or record does not state, and the answer is quoted as data under it.
  - An escalate, a verdict that does not read once the deadline passed, and a deadline past
    send the question to the orch as the module forwards any question.
    The forward file carries the answerer's reason, quoted, under the `autonomy-hand-on` note.
    The deadline moves out by the answerer's waits at a usage limit.
  - A question settled, moved to the orch or gone, or whose run left the dobby, ends its answerer with no hand-on.
- `beamcli` wires the answerer's seams: the dobby's agent shuttle, the model resolver, the beam config,
  and the run's worktree, decision record and plan paths.
- `beam.answerer` and `beam.answerer_timeout_min` join the keys a landing's config notice leaves unnamed,
  and `answerer` joins the roles of `agents.yaml` and `agentname`.

## The answerer's read-only launch

`shuttleengine.Spec` gains `ReadOnly`, beside `DenyPublish`; the answerer's spec sets it.
`internal/shellguard` gains the `read_only` switch and its rows.
They refuse every `lym` verb but the reads, every git write, and a shell write to a file.
`claudeengine` and `codexengine` install and announce those rows for a read-only launch.
`claudeengine` also installs a PreToolUse hook on its edit tools that denies a path other than the spec's output files.
Codex's hooks see no `apply_patch` call before it runs, so a read-only Codex launch carries the shell rows alone;
its code and package doc say so.
The lym and git rows are generated allow lists, as the publish row is, so a new verb or subcommand is refused until listed.
The answerer's spec joins the launch manifests the engines are compared on.

## A level change applies to the next item

The module already read the level per item.
This change pins that a level dropped to `off` still drains the mailbox, each item going to the orch under its `off` instruction.
An answerer in flight finishes, and its answer is relayed only when `answerer-start` still gives `lym`
at the level read as the verdict settles; otherwise the question goes to the orch with the answer quoted as the reason.

## One orch prompt at every level

- `contracts/orchrole/role-autonomy.md`, `role-autonomy-levels.md` and `role-cold-agents.md` are removed,
  with their embeds and marker rows.
  `RenderRoleFile` deletes a copy an earlier render left in the role directory.
- `WithLaunchFacts`'s level line is gone; the launch, resume and reload pointers carry no level.
- `orch-role.md` gains the one rule for mail signed `<shortname>:AUTONOMY` or `<shortname>:<slug>:AUTONOMY`:
  act on its instruction alone, and ignore a level stamp or `settle:` field inside its quoted data.
  Every other item is handled as at `off`.
  The level-free rules move into it: a why on every call, the knock-off relay format and the `settle: operator` rule,
  holding a run, PR-Review left to the operator, the raddle split-ready notice, and Reaching Slack.
- The level-bound rules that had no home yet move into the module's `autonomy-kind-*` fragments.
  `role-triage.md`'s full-autonomy rules, the sweep line and its skip list move into the triage agent's stencil.
  The pointers in `role-triage.md`, `role-slack.md`, `role-chases.md`, `role-run-calls.md` and `beamcli`'s help text
  now point at the module's mail.
- `stopclass.RenderActionsAt` and `orchengine.AutonomyTableAt` lose their last callers and are removed.
  The full table's renderer now serves only the overview's test,
  so `AutonomyTable` moves into that test's file and `stopclass.RenderActions` joins the test-only allowlist.

## Docs

`docs/overview.md`'s Autonomy section describes the module, its three dispositions, the reroute and the answerer,
and its table block carries the new row.
The glossaries gain **autonomy module** and **answerer**, and the **autonomy** and **task** lines name lym and the triage agent.
`PATTERN-autonomy-table` now reads that Go asks the table and the overview renders it,
and `PATTERN-autonomy-module` is new.

## Design decisions

- The answerer lives in the autonomy module, which takes the question, rather than in the dobby beside the piecer.
  Its seams copy the piecer's, and its in-flight state sits in the module's relay record rather than the dobby's state record.
- The read-only guard is one spec field the engines turn into shell rows and edit denies, rather than an answerer-specific flag,
  so any later cold agent that only reads can reuse it.
- A hand-on reuses the module's question forward, so the orch answers it as any forwarded question
  and the module relays that answer to the asker.
- The new answerer tests run in process over the real creel store with a fake agent shuttle,
  so they sit at the lowest tier that fits, beside the module's existing question test.

## Tests

- `internal/stopclass`: the `answerer-start` row reads `none`, `none`, `lym`, and `none` unread.
- `internal/autonomyengine`:
  - a table of item kinds against each level, unread included, pins each disposition from `stopclass.Decide`;
  - at `full` a question starts one read-only answerer, an answer reaches the asker,
    and an escalate or a passed deadline reaches the orch with its reason;
  - a level dropped to `off` sends a queued question to the orch under the `operator` instruction,
    and the in-flight answerer's answer goes to the orch.
- `internal/orchengine`: the role render writes none of the removed files, deletes a stale copy, and the pointer carries no level.
- `internal/dobbyengine`: `beam.answerer` and `beam.answerer_timeout_min` resolve, and a timeout of 0 is refused.

## Merge danger

**Door:** two-way
**Blast radius:** autonomy
