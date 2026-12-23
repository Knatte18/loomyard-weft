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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - stalled-hosted-pusher-not-recovered (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-ac39a7 -->
- Ruled by arbiter on 2026-12-20, on finding F1, at round 1 at Code-Bouncer of run dobby-pass-wave-c21aa2-decisions: Choice (a): accept that a stalled hosted pusher keeps its lock until the dobby restarts. The fixer adds a reason constant beside reasonHolderNotEnded in internal/runpusher/run.go saying the stalled pusher runs inside the dobby and a restart of the dobby frees the lock. noteTakeoverFailed writes that reason when endHolder declined to end an in_process holder. The change description's existing sentences on this stay. In-host recovery, choice (b), is not built in this run.
  Follow-up work outside the run, filed as the board note dobby-pass-wave-followup-ac39a7 (Recover a stalled hosted pusher inside the dobby).
<!-- /lym:ruling arbiter-r1-ac39a7 -->

<!-- lym:ruling arbiter-r1-5edc87 -->
- Ruled by arbiter on 2026-12-20, on finding F4, at round 1 at Code-Bouncer of run dobby-pass-wave-c21aa2-decisions: Choice (a): accept the process-wide push round window the dobby now sets, which the change description already records as a design decision. The fixer rewords the pusherCmd RunE comment above gitrepo.SetPushRoundWindow in internal/loomcli/pusher.go. The new comment says the window is process-wide and is set by a process whose pushes are its pusher's, or by one that hosts its pushers. Confining the window to the hosted pushers' rounds, choice (b), is not built.
<!-- /lym:ruling arbiter-r1-5edc87 -->
