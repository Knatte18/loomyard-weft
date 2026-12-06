# Plan a self-measuring entry's after figures as a post-landing step

An entry that measures a `lym` verb its own change alters, such as the cost of a `lym gate test` call, cannot take its after figures inside the run that makes the change.
The installed `lym` runs the old code until the change lands and is installed,
and running a branch build against the live hub would make that build the hub's config writer.
An earlier gate-cost entry was shaped without noting this, and its after measurement was dropped mid-run.

## What changes

- `internal/heddleengine/board-policy.md`, the shipped board policy that governs how entries are written, gains a rule in its Tasks section:
  such an entry plans only its before figures in its run,
  and its after measurement is a note of its own that depends on the entry, run once the landed `lym` is installed.
- `contracts/stencils/darn/darn-fragment-make-change.md` and `darn-fragment-make-change-gated.md`, the writer's measurement rules, gain the matching rule:
  when the change alters the code of the verb it measures, the writer plans no after figures,
  says so when it asks its parent for the measurement calls,
  files the after measurement as a note depending on the task,
  and names that note in its change description.

## Design decisions

- The rule sits in both places the issue names: where entries are written, so a new entry is shaped right,
  and where the writer reads its measurement rules, so an entry written before the rule is still flagged.
- The writer files the after measurement as a note rather than stopping, since its before figures and its code change remain valid work.

## Verification

Prose-only change to a shipped policy file and two stencils; no code or test changes.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
