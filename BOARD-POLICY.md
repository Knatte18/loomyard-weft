# Board policy

The `board-policy` skill as a worktree receives it: lym's policy, then this hub's rules.
lym rewrites this file whole at every heddle write; change an entry with `lym heddle set`, never this file.
`HEDDLE.md` lists every entry shown here by order and source, beside the other files heddle renders here.

## `.claude/skills/board-policy/SKILL.md`

Rendered at every worktree's anchor as the `board-policy` skill, which a session loads by that name.
It shows the file a repository meeting every entry's condition receives; `HEDDLE.md` marks an entry that carries one.

```markdown
---
name: board-policy
description: The policy for keeping the board on the operator's behalf — one finding per note, a body holds the current design only, propose bundles and wait for approval, release only on a named go-ahead bar the orch's exceptions under autonomy, and this hub's own rules after lym's. Used beside `ly:board`, which holds the commands.
---

<!-- rendered by lym heddle: change it with lym heddle set, never by hand -->

# LoomYard's own instructions

## What it covers

What a session keeping the board for the operator writes, and when; the `ly:board` skill holds the board commands.
A rule under "This repository's instructions" at the end of this skill is this hub's own and wins over one above it.

## Autonomy

`lym beam autonomy` prints the worktree's autonomy level and the table of what each level lets the orch decide.
Look the row of a step up in it and act on its cell at the level printed.
A rule below that waits for the operator names its row.
For the hub's orch, the cell gives the steps the table gives it, reported where the table says so.
Any other session follows the rules below at every level.

## Notes

- File a proposal as a note at once.
- One finding per note, as what was seen plus the idea.
  A finding that repeats an existing note, or corrects its subject, goes into that note;
  any other is its own note, even when its work overlaps another entry.
- A note waiting for another entry, such as a running task, names it in `depends_on`.
  An entry of a hub `lym creel hubs` lists is named `<hub shortname>:<slug>`, such as `ten:standing-approval`.
  A wait on something that is no board entry, such as a release tag, names the entry that makes it.
- A note of type `user` is a task for the operator: a step only they can take and can take now,
  such as approving a tenter policy or running a trial by hand.
  It stands on the board only while that holds; it never runs and is never promoted.
  A step that waits on another entry is filed once that entry lands, never before, and carries no `depends_on` of its own.
  An entry that waits on the step names its note in `depends_on`;
  until that note is filed, the entry is parked, its park reason naming the step and the entry the step waits on.
  Close the note done on the operator's word that the step is taken, or once the step shows done,
  such as an approval that now passes.
  `lym board list --text --label user` lists what the operator can do now.
- Never file a note whose work is to record a case from a live session or to replace a rebuilt stand-in with a recording.
  A rebuilt stand-in stays, marked as rebuilt with its source, until its kind's contract test records it again.
- A body holds only the current design, and must work without the hub's config.
  When something newer replaces part of it, rewrite the body in one write, dropping what was replaced.
- Write an operator decision made in chat on an entry no run holds into its body in the same turn.
- Set a priority only when the operator names one.
- Where the `task-from-note` or `note-remove-merge` row reads `operator`,
  keep triage drafts off the board: show a curation proposal in chat, its draft in `.scratch/`,
  and change the board only once the operator decides.

## Tasks

- Where the `task-from-note`, `release-draft` or `note-remove-merge` row reads `operator`,
  the operator decides which notes become tasks and when a task is released:
  propose the bundle and its release, and merge, promote or release only on the operator's go-ahead naming that step,
  never inferred from a question, a rejected alternative or an answer to another question.
- A `feature` note needs design and the operator's input:
  making a task of one, or releasing a draft task labelled `feature`, is the `feature-note` row's.
  Where that row reads `operator`, propose the step and take it only on the operator's go-ahead naming it.
- A `research` note's work, a trial included, runs only where the board shows it running:
  no session carries it out by hand while the note stands waiting.
  A `research` note whose `depends_on` names no open entry is the `research-note` row's:
  as that row gives you, promote it to a darn task and release that task, so its run does the work.
  Give a study, bench, spike or measurement profile `research`,
  and a trial, walk or test drive against a real hub profile `driver`.
  When a dedicated agent does the work instead, first set the note's status to `running under <agent name>`
  with `lym board set-status`, and clear it with a null status once the work ends.
  Triage and the sweep leave such a note to you, so find it on your own reads of the board.
- Fewer, larger tasks: one run for notes whose fixes touch the same packages;
  notes about different packages stay apart, whatever theme they share.
- A rename is a task of its own, mechanical and by script, with nothing else in it and no other run in flight:
  it depends on every task released before it, and every task made before it lands depends on it.
- A full body is no reason to lower a task's Discussion rounds.

## Recipes

- Propose a motif only for building something new whose scope needs real planning, or whose design needs a Discussion with the operator;
  never for a bug fix or a light enhancement inside the frames and patterns the code already has.
  Such work runs darn with no motif first, with profile `solid` when it needs more review.
- Never set `recipe: arras` on an entry: arras runs only on a part a raddle run files from a motif's stored record.
  Never set `recipe: tapestry`.
- Never change raddle's choice of a part's recipe, arras or darn, on your own judgment; the operator may name darn.

## Profiles

Read the change's size in the code before choosing a profile, and set it before the task's run starts.
A part that looks large raises the task's profile and stays in it.
`lym board profiles` lists what each profile sets:

- `speed`: a trivial change.
- `light`: an ordinary change.
- `solid`: data risk, a wide change, a bundle, several bugs, or any change that needs more review.
- `wide`: a change whose errors would cost the most, which needs more review than `solid` gives.
- `lean`: an `arras` task whose plan is plain, such as mechanical steps in known patterns, with a lighter plan review.
- `docs`: documentation that writes no report.
- `research`: a study, bench, spike or measurement, or the analysis of a driver's report, whose writer commits a report.
- `driver`: work that runs things against a real hub, such as trials, walks and test drives,
  whose writer commits its own report of what it ran and recorded.

Hand-write `run_settings` review bounds only when no profile fits.

## Benches and measurements

- An approved bench, spike, trial or other exploration is a `research` or `driver` task in its own worktree,
  its report landing as a commit.
  Its body states an exact cap on runs, inputs, models, efforts and repeats by number,
  one or two inputs unless the operator names more.
  It states who runs each trial program from which directory, the writer from its pane or the operator from a host shell;
  each standing rule of the writer's it lifts for them, such as where scratch files go or no processes from the shell,
  the writer keeping every other rule and shell guard; and any program run with `TMUX` removed from its environment.
- An entry that measures a `lym` verb its own change alters, such as the cost of a `lym gate test` call,
  plans only its before figures in its run.
- Put a regression scope the operator decides in discussion in the entry's `run_settings` before its run starts:
  `{"drift": {"scope": "full"}}`, `{"drift": {"scope": "off"}}` or `{"drift": {"scope": "partial", "skip": ["<test>", ...]}}`.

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
  each part still runs its own Discussion.
- Send a case that belongs to the orch (Entries a run holds) back to the operator, naming the orch.
- When the cases are written, say so in one line; the operator closes the session, with nothing to hand off.

# This repository's instructions

## Nicknames

- Read "Sketch" (capital S) as the decision record: the approved record a Discussion writes, stored on the board for a discussed entry.
- Read "Merriam" as webster's long-lived master session, which forks one implementer per batch.
- Read "auto" as the `beam.autonomy` setting, and "auto full" or "full auto" as its `full` level.
- Use every nickname in this list freely with the operator.
- Keep the formal names in code, files, verbs and specs.
```
