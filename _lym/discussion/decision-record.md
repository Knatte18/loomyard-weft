## Goal

```markdown
Report: `docs/research/dobby-pass-wave-followup-004f87.md`, the deployed dobby measured on Neve on 2026-12-19 while it drove 13 to 15 runs.

## Seen

After the in-process passes, the dobby's direct children fell from about 3,600 starts per hour to about 270.
About 161 per hour of those are `lym loom pusher` processes, one per round window per run.

## Wanted

- The dobby runs each run's pusher work in its own process, as it now runs the passes, so no `lym loom pusher` process starts per round window.
- Measure the dobby's direct child starts per hour before and after on a hub driving several runs, and state both in the change description.

The dobby's own CPU, about 0.4 of a core, is left as it is: no profiling work in this task.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-20): Measure: cite the study as before, no live sample, no after call

Decision: Before is the study's figure in docs/research/dobby-pass-wave-followup-004f87.md (269 direct children per hour, 161 of them pushers, with 13 to 15 runs, on efe698cce); take no new sample on Neve. The after figure is not measured in this run: the change description states that pusher starts fall to zero by construction, and that the remaining direct child rate is measured after deploy. File no board note for it.

Rationale: The installed lym runs the old code, so no after figure can be taken inside the run, and a live ps loop on Neve reads a dobby driving other runs without adding to the study's figure.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
