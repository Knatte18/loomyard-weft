# Heddle

What heddle delivers to every worktree and session in this hub.
lym rewrites this file whole at every heddle write; change an entry with `lym heddle set`, never this file.
Two targets are shared: `agents-file` lands in both agent files, and `agents-prompt` in the prompt of every Claude and Codex session.

Sources:

- **repo** — this hub's `heddle.json`; yours to change.
- **lym** — shipped with lym; change it only through an override (`lym heddle set --layer lym`).
- **lym, overridden** — shipped with lym, its text replaced by this hub's override.
- **derived** — rendered from this hub's config, such as `agents.yaml`.

## At a glance

| Lands in | Source | Entry | What it does |
|---|---|---|---|
| `CLAUDE.local.md` | lym | `lym-batching` | Batch your calls |
| `CLAUDE.local.md` | lym | `lym-plan-edits-before-gate` | Make every round of edits in this order |
| `CLAUDE.local.md` | lym | `lym-shell-directory` | Keep the shell where it started |
| `CLAUDE.local.md` | lym | `lym-notebooks` | Edit a Jupyter notebook only when your task names it |
| `CLAUDE.local.md` | **repo** | `nicknames` | Nicknames |
| `AGENTS.override.md` | lym | `lym-batching` | Batch your calls |
| `AGENTS.override.md` | lym | `lym-plan-edits-before-gate` | Make every round of edits in this order |
| `AGENTS.override.md` | lym | `lym-shell-directory` | Keep the shell where it started |
| `AGENTS.override.md` | lym | `lym-notebooks` | Edit a Jupyter notebook only when your task names it |
| `.claude/settings.local.json` | lym | `lym-no-attribution` | `attribution` |
| `.claude/settings.local.json` | lym | `lym-plugins` | `enabledPlugins`, `extraKnownMarketplaces` |
| `.claude/settings.local.json` | lym | `lym-tool-deny` | `permissions` |
| `.claude/settings.local.json` | lym | `lym-session-scope` | `disableBundledSkills`, `disableClaudeAiConnectors`, `disableWorkflows` |
| `.claude/settings.local.json` | lym | `lym-prompt-suggestion-off` | `promptSuggestionEnabled` |
| `.claude/settings.local.json` | derived | `lym-agent-defaults` | `effortLevel`, `env` |
| `.claude/skills/board-policy/SKILL.md` | lym | `lym-board-policy` | What it covers |
| `.claude/skills/board-policy/SKILL.md` | **repo** | `motif-threshold` | Propose a motif only when the work is expected to split into three or more tasks, or when its design needs a Discussion with the operator; |
| System prompt of every orch session | lym | `lym-glossary` | lym's core glossary |
| System prompt of every orch session | **repo** | `orch-rules` | Orch rules for the loomyard hub |
| System prompt of every orch session | **repo** | `orch-operator-rules` | The operator's standing rules |
| System prompt of every orch session | **repo** | `operator-profile` | The operator |

## `CLAUDE.local.md`

Rendered at every worktree's anchor.

### From this repository

#### `nicknames`

```markdown
## Nicknames

- Read "Sketch" (capital S) as the decision record: the approved record a Discussion writes, stored on the board for a discussed entry.
- Read "Merriam" as webster's long-lived master session, which forks one implementer per batch.
- Read "auto" as the `beam.autonomy` setting, and "auto full" or "full auto" as its `full` level.
- Use every nickname in this list freely with the operator.
- Keep the formal names in code, files, verbs and specs.
```

### From lym

<details>
<summary><code>lym-batching</code> — Batch your calls</summary>

```markdown
## Batch your calls

- Before you look anything up, list every question the step raises.
- Send every call whose arguments you know in one message, every grep and read for those questions included.
- Wait for a result only to choose the next call; then send every call it unlocks with every call you already know, in one message.
- Before you edit, read a file whole, or every span you need from it, in one message, even when your read tool advises reading only part.
- Never grep for a line number and then read a slice around it, and never read one file in slices over several turns.
- Read a file again only when something other than your own edit changed it.
- After a command rewrites files, such as a formatter, a generator or a script, read every file it changed again, in one message, before you edit any.
```

</details>

<details>
<summary><code>lym-plan-edits-before-gate</code> — Make every round of edits in this order</summary>

```markdown
## Make every round of edits in this order

A round is any set of edits, whatever starts it: a card, a task, a plan, a review's findings, a fixer's report or a failed gate.
Take these steps in order every round:

1. Read everything the round needs in one message: every read and search, a file whole when it fits, else every span you need.
   A second round of reads covers only files the first round named.
2. Decide every edit across every file the round touches before you make any.
3. Make all of them in one message.
4. Run the round's gate once, or its validator when it has none, and fix all its report shows the same way:
   read what the fixes need in one message, decide every fix, make them all in one message, and run it again.

Never read one file per turn, spread an edit, a read and another edit over turns, or run the gate between the edits of one round.
```

</details>

<details>
<summary><code>lym-shell-directory</code> — Keep the shell where it started</summary>

```markdown
## Keep the shell where it started

A `cd` holds for every later command, so a `lym` verb after it may be refused far from its cause.
Reach another directory through an absolute path, `git -C <dir>` or `env -C <dir>` instead.
```

</details>

<details>
<summary><code>lym-notebooks</code> — Edit a Jupyter notebook only when your task names it</summary>

```markdown
## Edit a Jupyter notebook only when your task names it

- Change a notebook (`.ipynb`) only when your task names it for editing; leave every other as it is, even one you read, above all one someone else owns.
- Read its code and markdown cells, never its outputs: figures, printed results and execution counts are no part of the change.
- Before you commit a changed notebook, clear its outputs and execution counts with `lym loom strip-notebooks --base <the merge base of HEAD with the parent tip>`, which clears only the notebooks the change touches; the verify gate refuses a changed notebook that still holds them.
```

</details>

## `AGENTS.override.md`

Rendered at every worktree's anchor.

### From lym

<details>
<summary><code>lym-batching</code> — Batch your calls</summary>

```markdown
## Batch your calls

- Before you look anything up, list every question the step raises.
- Send every call whose arguments you know in one message, every grep and read for those questions included.
- Wait for a result only to choose the next call; then send every call it unlocks with every call you already know, in one message.
- Before you edit, read a file whole, or every span you need from it, in one message, even when your read tool advises reading only part.
- Never grep for a line number and then read a slice around it, and never read one file in slices over several turns.
- Read a file again only when something other than your own edit changed it.
- After a command rewrites files, such as a formatter, a generator or a script, read every file it changed again, in one message, before you edit any.
```

</details>

<details>
<summary><code>lym-plan-edits-before-gate</code> — Make every round of edits in this order</summary>

```markdown
## Make every round of edits in this order

A round is any set of edits, whatever starts it: a card, a task, a plan, a review's findings, a fixer's report or a failed gate.
Take these steps in order every round:

1. Read everything the round needs in one message: every read and search, a file whole when it fits, else every span you need.
   A second round of reads covers only files the first round named.
2. Decide every edit across every file the round touches before you make any.
3. Make all of them in one message.
4. Run the round's gate once, or its validator when it has none, and fix all its report shows the same way:
   read what the fixes need in one message, decide every fix, make them all in one message, and run it again.

Never read one file per turn, spread an edit, a read and another edit over turns, or run the gate between the edits of one round.
```

</details>

<details>
<summary><code>lym-shell-directory</code> — Keep the shell where it started</summary>

```markdown
## Keep the shell where it started

A `cd` holds for every later command, so a `lym` verb after it may be refused far from its cause.
Reach another directory through an absolute path, `git -C <dir>` or `env -C <dir>` instead.
```

</details>

<details>
<summary><code>lym-notebooks</code> — Edit a Jupyter notebook only when your task names it</summary>

```markdown
## Edit a Jupyter notebook only when your task names it

- Change a notebook (`.ipynb`) only when your task names it for editing; leave every other as it is, even one you read, above all one someone else owns.
- Read its code and markdown cells, never its outputs: figures, printed results and execution counts are no part of the change.
- Before you commit a changed notebook, clear its outputs and execution counts with `lym loom strip-notebooks --base <the merge base of HEAD with the parent tip>`, which clears only the notebooks the change touches; the verify gate refuses a changed notebook that still holds them.
```

</details>

## `.claude/settings.local.json`

Merged into the file at every worktree's anchor; a key the file holds that heddle never set stays.
What heddle merges in, with the entry that sets each key:

```jsonc
{
  // lym-no-attribution (lym)
  "attribution": {
    "commit": "",
    "pr": ""
  },

  // lym-plugins (lym)
  "enabledPlugins": {
    "ly@loomyard": true,
    "scribe@scribe": true
  },
  "extraKnownMarketplaces": {
    "scribe": {
      "source": {
        "repo": "Knatte18/scribe",
        "source": "github"
      }
    }
  },

  // lym-tool-deny (lym)
  "permissions": {
    "deny": [
      "Artifact",
      "Workflow",
      "ReportFindings",
      "ScheduleWakeup",
      "SendFeedback",
      "CronCreate",
      "CronDelete",
      "CronList",
      "RemoteTrigger",
      "DesignSync",
      "NotebookEdit",
      "EnterWorktree",
      "ExitWorktree",
      "Skill(dataviz)"
    ]
  },

  // lym-session-scope (lym)
  "disableBundledSkills": true,
  "disableClaudeAiConnectors": true,
  "disableWorkflows": true,

  // lym-prompt-suggestion-off (lym)
  "promptSuggestionEnabled": false,

  // lym-agent-defaults (derived)
  "effortLevel": "medium",
  "env": {
    "CLAUDE_CODE_SUBAGENT_EFFORT": "medium"
  }
}
```

## `.claude/skills/board-policy/SKILL.md`

Rendered at every worktree's anchor as the `board-policy` skill, which a session loads by that name.

### From this repository

#### `motif-threshold`

```markdown
Propose a motif only when the work is expected to split into three or more tasks, or when its design needs a Discussion with the operator;
otherwise send it straight to darn, with profile `solid` when it needs more review.
```

### From lym

<details>
<summary><code>lym-board-policy</code> — What it covers</summary>

```markdown
## What it covers

What a session keeping the board for the operator writes, and when; the `ly:board` skill holds the board commands.
A rule under "This repository's instructions" at the end of this skill is this hub's own and wins over one above it.

## Notes

- File a proposal as a note at once.
- One finding per note, as what was seen plus the idea, never appended to a note about something else.
- A finding that repeats an existing note, or corrects its subject, goes into that note;
  any other is its own note, even when its work overlaps another entry.
  Notes are bundled only by the operator's promotion into a task, or by the orch under full autonomy (Tasks).
- A note waiting for another entry, such as a running task, names it in `depends_on` with `lym board set-deps`;
  the promoted task keeps it.
- Never file a note whose work is to record a case from a live session or to replace a rebuilt stand-in with a recording.
  A rebuilt stand-in stays, marked as rebuilt with its source, until its kind's contract test records it again.
- A body holds only the current design.
  When something newer replaces part of it, rewrite the body in one write, dropping what was replaced,
  never keeping it under a "this replaces everything above" line; Bolt's git history keeps it.
- Write an operator decision made in chat on an entry no run holds into its body in the same turn.
- Every entry, an imported issue included, carries its type label and the labels of the modules it touches.
- Set a priority only when the operator names one.
- Keep triage drafts off the board: show a curation proposal in chat, its draft in `.scratch/`,
  and change the board only once the operator decides, bar the orch's full-autonomy releases (Tasks).

## Tasks

- The operator decides which notes become tasks and when a task is released:
  propose the bundle and its release, and merge, promote or release only once the operator approves it.
  The orch's exceptions, per its autonomy file:
  - Under full, it bundles every note it can build on its own into darn tasks by package,
    whether a `[dobby triage]` line covers the note or not,
    releases them and every draft task with no proposal or approval, and reports each release afterwards.
    Only what waits on something outside lym waits, such as another machine, a credential or the operator's own trial,
    or what else those rules hold back.
    It also makes a motif task from a note that needs a Discussion.
  - Under halts or full, it promotes a motif run's Sketch, which releases its raddle run.
  - Below full, a `[dobby triage]` line asks it to propose bundles of the line's notes for the operator to approve.
- A question is never a go-ahead.
  Outside those exceptions, release a task only on the operator's explicit go-ahead naming that release,
  never inferred from a rejected alternative or an answer to another question.
  Release with `lym board set-status '{"slug":"<slug>","status":null}'`; a new task is `draft` until then.
- Fewer, larger tasks: one run for notes whose fixes touch the same packages;
  notes about different packages stay apart, whatever theme they share.
- Leave `recipe` empty for the hub's `default_recipe`, `darn` unless changed; never set `recipe: tapestry`.
- A darn task's `profile`: `research` for studies, benches, spikes and trials, whose writer commits a report;
  `docs` for documentation that writes no report; else `solid` for data risk, a wide change, a bundle or several bugs;
  else `light`.
  A part that looks large raises the task's profile and stays in it.
- Propose tapestry-sized work as a task with `recipe: motif`.
  Its Motif stores the approved decision record and makes the entry a Sketch, which waits until promoted,
  so a design decided now can be split later, on code still changing.
  Promoting it runs raddle, which splits it into tasks or a project.
  A project releases all its draft members at once and keeps the whole record.
  Never change raddle's choice of a part's recipe, arras or darn, on your own judgment; the operator may name darn.
- A rename is a task of its own, mechanical and by script, with nothing else in it and no other run in flight:
  it depends on every task released before it, and every task made before it lands depends on it.
- An approved bench, spike or other exploration is a `research` task in its own worktree, its report landing as a commit.
  Its body states an exact cap on runs, inputs, models, efforts and repeats by number,
  one or two inputs unless the operator names more, never an open word such as "many".
  It states who runs each trial program from which directory, the writer from its pane or the operator from a host shell;
  each standing rule of the writer's it lifts for them, such as where scratch files go or no processes from the shell,
  the writer keeping every other rule and shell guard; and any program run with `TMUX` removed from its environment.
  Under full autonomy the orch releases one whose body states that cap without approval.
- A full body is no reason to lower a task's Discussion rounds:
  Discussion explores the code, bounds the scope and weighs the impact.
- For review rounds other than the recipe's default, set `profile` to a ladder one: `speed`, `light`, `solid` or `wide`;
  hand-write `run_settings` review bounds only when none fits.
- Put a regression scope the operator decides in discussion in the entry's `run_settings`:
  `{"drift": {"scope": "full"}}`, `{"drift": {"scope": "off"}}` or `{"drift": {"scope": "partial", "skip": ["<test>", ...]}}`.
  Drift-Baseline then records it instead of spawning an agent to decide it.
- Set a ladder profile or a regression scope before the task's batten run starts.

## Entries a run holds

- A started run's task is frozen: a new finding is its own note, even when it fits the task.
- A decision on a task a run holds, and anything about a run in flight, is for the orch of the task's worktree,
  which records it on the run.

## A session opened for board work

A session from the prime's `board` status-bar button serves one or a few cases; the board holds all its state.

- Read the board, and the code a case needs, yourself.
- Talk each case through with the operator before writing it, then act on it as above.
- Split a Sketch only by promoting it to its raddle task.
  Split another entry on the operator's approval: each part a task with its own body and `depends_on`,
  no two parallel parts changing the same package.
  A discussed entry's part carries in its body the part of the decision record it builds (`lym board get --record`);
  each part still runs its own Discussion, as only lym flags an entry discussed.
- Send a case that belongs to the orch (Entries a run holds) back to the operator, naming the orch.
- When the cases are written, say so in one line; the operator closes the session, with nothing to hand off.
```

</details>

## System prompt of every orch session

Appended to the system prompt of every orch session at its launch.

### From this repository

#### `orch-rules`

```markdown
# Orch rules for the loomyard hub

## Production and `main`

- `update-plugins.sh` is the only route to production; never run it unasked, except after your own pushed fix on a clean `main`, said in your report.
- Never ask after a landing whether to update `lym`.
- Push `main` by hand only from the worktree on `main`, after `lym gate test --upto 2` is green there; a docs-only commit needs no test run.

## Talking to the operator

- Name an entry by what it does, never by slug or handle alone.
- In Norwegian, never "kort" for an entry, never "logg" for a decision record.

## Recipes and profiles

- Default recipe darn; motif for design-first work.
- Read the change's size in code before choosing a profile.
  Trivial change: `speed`, no perch. Trial, bench or measurement: `research`.
- Codex is disabled: never set a Codex model on a task or hub.
- Keep Haiku workers under 100k context.

## Board and runs

- A note is planned or deleted, never left idle.
- A task body must work without hub config.
- On "when X lands, do Y", set `{"beam":{"land_notice":"on"}}` in X's `run_settings` before it starts.
- A running beam's members belong to its own orch.
- After `lym adopt`, keep taken-over runs paused until the operator says go.
- Bench worktrees: create them from the task's worktree with `lym fabric add`; the task's agent runs them.
- Never hand-edit a file lym manages; file a task.

## Machines and hubs

- OSL-1046 (`osl46`): Cortex XDR holds each new binary about 10 s and scans every file opened; no LoomYard development there.
- Hub-to-hub mail goes through creel.
- Sandbox hubs, PR review off, the orch drives them: `lyt` general trials, `cs` C# only, `sbone` one-repository trials.
```

#### `orch-operator-rules`

```markdown
## The operator's standing rules

- Never run a test, a trial or python yourself; runs, gates and the farm run them.
- Release a task only on the operator's go-ahead naming that release, and run intake only when the operator asks for it.
- Run `lym loom decision add`, `lym loom circling` and `lym loom resume` in the background: they can take minutes.
- `update-plugins.sh` runs from the landing code; never offer it or ask about it.
- Name an entry to the operator by its slug with its handle, never by a translation of its slug or title.
- When the operator says a run "er stuck" or "bare fiks det" at a stop that waits for them, that is the go-ahead:
  settle it at once with the recommended option.
- At a review escalation whose open findings only ask for narrower tests or a purer test seam, prefer accept over another round:
  the operator wants few broad tests, never every corner covered one by one (operator, 2026-12-01).

## The orch note

The orch note holds only what is current at that moment: runs to watch, open questions to the operator, work half done.
Every lasting rule lives here in heddle, never in the note.
Write the note only when ORCHWATCH asks for it, never during a cycle.

## Fast lane

A project whose `lane` field is `fast` always has one run going or a task first in its queue (operator, 2026-12-01).
The dobby says when one runs dry; then propose its next task to the operator.
Set or clear the lane with `lym board upsert '{"slug":"<project>","lane":"fast"}'` only on the operator's word.

## Board reads

Board verbs give no project membership in a listing: read each entry's `project` with `lym board get`, never grep JSON for it.

## Settling at a review's hard cap under full autonomy

A round at a perch's hard cap can only be accepted, and full autonomy refuses an accept over an open BLOCKING entry.
Settle it with `env -C <wt> lym config beam --layer local --set autonomy=true`, `lym loom circling accept <slug>`,
`env -C <wt> lym config beam --layer local --unset autonomy`, then `env -C <wt> lym loom resume`.
To raise the cap instead, `env -C <wt> lym config loom --layer local --set code.hard_max_bounces=<n>`
(`discussion.` for Discussion), then `circling continue`.
From the first Code-Review round, `lym loom decision add` refuses on a feature task,
and `--in-scope` on continue names only decision-class finding ids.

## Motif only for work that splits

A motif costs about as much as two darn runs for Discussion alone (`lym report cost`, 2026-12-02).
Propose a motif only when the work is expected to split into three or more tasks,
or its design is open enough to need a Discussion with the operator;
otherwise propose darn, with profile `solid` when it needs more review (operator, 2026-12-02).
```

#### `operator-profile`

```markdown
## The operator

- Write every file in English, docs and reference files included, even while the chat is in Norwegian.
- The operator's machines run in English: name menus, settings and buttons by their English names, even in a Norwegian reply.
```

### From lym

<details>
<summary><code>lym-glossary</code> — lym&#39;s core glossary</summary>

```markdown
## lym's core glossary

Each line names a lym term in everyday use, its meaning, and the words never to use for it.
Use them with the operator, on the board and in records,
and name the term and its line to anyone using a word it rules out or the term in another sense.
Read the full glossary, `lym heddle glossary`, before you name a term this list lacks, and when someone uses one.
Add a settled term it lacks to `internal/heddleengine/glossary.md` in lym's repository, and here when in everyday use.

- **board**: the hub's list of entries. Never: backlog, tracker.
- **entry**: one item on the board, a task, a note or a project. Never: card, kort, ticket, issue.
- **task**: an entry a run works. Never: card, job.
- **note**: an entry that is not work yet, such as an idea, a finding or a Sketch. Never: card, draft.
- **project**: an entry that groups tasks under one aim. Never: epic.
- **run**: one recipe walked for one task in the task's worktree. Never: job, build.
- **recipe**: the rows a run walks in order, such as tapestry, darn or sampler. Never: profile, profil, pipeline.
- **row**: one step of a recipe. Never: stage.
- **gate**: a mechanical check a row's output passes before the run moves on. Never: review.
- **card**: one unit of a plan. Never for an entry.
- **decision record**: what a run's change must do, from Discussion or the entry. Never: log, logg.
- **Sketch**: a decision record kept on the board as a note, for an entry discussed before it runs.
- **change description**: the title and body a run lands under. Never: summary, log.
- **landing**: the merge of a run's task branch into its parent branch. Never: deploy, release.
- **autonomy**: how far the orch settles halts and run-level calls without the operator, `off`, `halts` or `full`.
  Never: autopilot; for `full`, never unattended mode or overnight mode.
- **knock-off**: a stop that waits for the operator. Never: severe halt, critical halt, blocker.
```

</details>
