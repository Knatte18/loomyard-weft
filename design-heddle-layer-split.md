# Split heddle rules into shipped, repository and operator layers

`heddle-layer-split` · Note · enhancement, heddle, orch

## What was seen

Almost every orch rule sits in this hub's repository layer of heddle, though most of them hold for every hub that runs lym.
The orch prompt's shipped layer holds only `lym-glossary`.
The repository entries `orch-rules`, `orch-operator-rules` and `operator-profile` mix three kinds of rule with no line between them,
and repeat each other: the motif rule stands in three places (both orch entries and `motif-threshold`),
the `update-plugins.sh` rule in two, and the rule for naming an entry to the operator in two, worded nearly opposite.

## The idea

Split every heddle rule by where it holds:

1. Shipped, for every hub that runs lym.
   Examples from the orch entries: run `decision add`, `circling` and `resume` in the background;
   a note is planned or deleted; a task body works without hub config;
   read project membership with `lym board get`; `land_notice` for "when X lands, do Y";
   a beam's members belong to its own orch; keep adopted runs paused; bench worktrees through `lym fabric add`;
   never hand-edit a file lym manages; the fast lane; settling at a review's hard cap under full autonomy;
   the orch note rules; hub-to-hub mail through creel; default recipe darn and choosing a profile by the change's size;
   the motif threshold.
2. This repository only.
   Examples: `update-plugins.sh` and pushing `main` after `lym gate test --upto 2`; Codex disabled;
   OSL-1046; the sandbox hubs `lyt`, `cs` and `sbone`; the nicknames that name loomyard's own parts.
3. The operator's own, across every repository the operator runs.
   Examples: the Norwegian words never used, files in English, machines in English,
   "er stuck" as a go-ahead, few broad tests over many narrow ones.
   Heddle has no layer for this today: it has only shipped and repository.

The work audits every heddle entry, every target and not the orch prompt alone,
moves each rule to its layer, removes the repeats, and settles where the third kind lives.
Rules already in a shipped skill, such as release only on a go-ahead and intake only when asked, are dropped from the repository layer.

## Names

Each entry's slug says which layer it belongs to, so two entries never read as the same thing:

- `lym-orch-rules`: shipped, the orch rules for every hub, beside `lym-glossary`.
- `repo-orch-rules`: this repository's own orch rules, today's `orch-rules`.
  `lym orch rules --from` writes this entry, so `orchRulesSlug` in `internal/orchcli/rules.go` moves with it,
  and a hub that has an `orch-rules` entry keeps working.
- `operator-rules`: the operator's own rules, today's `orch-operator-rules` and `operator-profile` in one entry.

## A much shorter board policy

The shipped `lym-board-policy` (`internal/heddleengine/board-policy.md`, about 1,400 words) is far too long and disordered.
Its Tasks section alone is about 60 lines, most of them the orch's exceptions under halts and full autonomy,
which the orch's autonomy rules already give,
and much of the rest restates the `ly:board` skill: release, promote, `set-deps`, Sketches, raddle, profiles and `run_settings`.
Cut it hard: keep only the policy, each rule once, and point to `ly:board` for commands and to the autonomy rules for the orch's exceptions.
The profile section below is part of what remains.
The policy's "per its autonomy file" names no file that exists:
the orch's autonomy rules are the stencils under `contracts/stencils/autonomy/`, one per kind of mail,
such as `autonomy-kind-draft-offer.md` for releasing an offered draft task,
and each reaches the orch inside the forward file of its mail.
The cut policy points there by that name.

## The motif threshold

The rule for when to propose a motif stands in four places:
the repository entry `motif-threshold`, a section of `orch-operator-rules`, a line of `orch-rules`,
and the shipped board policy's "Propose tapestry-sized work as a task with `recipe: motif`".
The threshold holds for every hub, since a motif's Discussion costs about two darn runs whatever the repository:
propose a motif only when the work is expected to split into three or more tasks, or its design needs a Discussion with the operator;
otherwise darn, with profile `solid` when it needs more review.
It replaces "tapestry-sized" in the shipped board policy, and the three repository copies are removed.

## Who reads the board policy

The board policy is the skill `board-policy`, rendered into every worktree.
Only the orch loads it, by its skill list in `internal/agentconfig/template.yaml`, and so does a board session the prime's `board` button opens.
The triage agent, which bundles notes and makes motif tasks under full autonomy, loads only `scribe:prose` and `ly:board`;
board-tidy loads `ly:board` alone.
`contracts/orchrole/role-triage.md` still names the policy by its retired name `ly:board-policy`.
Every role that picks a recipe or profile for an entry loads `board-policy`, so one place reaches them all.

The rule that a wait goes in `depends_on`, never in prose, reaches the orch through both skills and raddle through its own template;
the triage agent sets none by design, and the orch sets them when it is offered the draft.
A run's writer and a plan's card file follow-up notes (`darn-template-write.md`, `loom-template-plan.md`),
yet they load neither `ly:board` nor `board-policy`, and their templates say nothing of `depends_on`,
so a follow-up that waits on its own task can name that wait only in its body.
They get the rule in the few lines that tell them to file a note.

## Entries that fit only some repositories

The shipped `lym-notebooks` speaks only to a repository with Jupyter notebooks, yet it renders into every hub, a Go or C# hub included,
because a heddle entry has no condition: its fields are slug, order, targets and text.
Let a shipped entry name a condition, here that the repository tracks a `.ipynb` file, and render it only where that holds.

## Profiles

The shipped rules explain every profile `lym board profiles` lists, and when to choose each:
today `docs`, `driver`, `lean`, `light`, `research`, `solid`, `speed` and `wide`.
The shipped board policy names `driver`, `research`, `docs`, `solid` and `light` for darn and the ladder `speed` to `wide`, but never `lean`;
this hub's `orch-rules` still sends a trial to `research`, which `driver` now covers.
The rules state each profile's purpose and leave its models and bounds to `lym board profiles`,
so a changed profile leaves no stale text behind.
