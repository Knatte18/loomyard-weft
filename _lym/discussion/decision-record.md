## Goal

```markdown
## Seen

The dobby starts one `lym batten run <slug>` process per run, each at about 300 MB resident.
On 2026-12-18 the prime's dobby held twenty of them, about 6 GB, before any gate ran:
nine new runs, plus landed runs still in their cleanup rows.
They counted against one memory scope, and the kernel killed the dobby with them.

## What to build

The dobby drives every run of its beam inside its own process, one goroutine per run,
instead of one `lym batten run` process per run.
A run's own children, such as its Claude sessions, its gate calls and its `lym shed step` loop, are unchanged.
One run's panic or error ends that run's goroutine and halts the run, never the dobby or another run.

## Bounds

- No test is cut or replaced.
- `lym batten run <slug>` stays as a verb for a hand-driven run.
- The change description names the dobby's resident memory and process count with nine runs, before and after.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-18): Before figures now, after figures in note E3

Decision: The change description states the before figures only: the resident memory and process count of the live dobby and its lym batten run children, read once now with ps on the installed build, with the runs going at that moment stated; where ps cannot see them, the figure derived from the entry's Seen measurement, named as derived. The after figures are measured after landing and deploy under note dobby-pass-wave-followup-004f87 (E3), which the run amends, not a new note.

Rationale: Board policy: an entry measuring a lym verb its own change alters plans only its before figures in its run; E3 already holds the after-deploy dobby measurement, so one note carries it.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - bootstrap-child-ended-outside-runproc (class design, severity BLOCKING, open in rounds 2)
  - inprocess-pass-rewrites-process-pause-gate-slug (class design, severity BLOCKING, open in rounds 1, 2)
  - new-guard-behaviours-untested (class scope, severity MEDIUM, open in rounds 1, 2)
  - panic-containment-only-on-pass-goroutine (class decision, severity MEDIUM, open in rounds 1, 2)
  - replaced-binary-hold-stalls-all-runs (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-408e71 -->
- Ruled by parent on 2026-12-18, on finding F1: Accept: a running in-process pass is not held by any pause, as the setGateSlug comment and Open risks now say; a pause still refuses a new pass and the pass's children keep their gates. Option (a), the pass's slug and context carried to the gate with the dobby loop ungated, goes to a follow-up note. Why: a hub-scope gate deadlocks the catch-up under a hibernate, and (a) reaches past the task's closed scope.
<!-- /lym:ruling parent-408e71 -->

<!-- lym:ruling parent-d2197f -->
- Ruled by parent on 2026-12-18, on finding F14: Accept the fix of d646dd067 and dd444ed67: exec.Command, proc.Detach, a runproc record under RoleBootstrap, cmd.WaitDelay kept only to close pipes. Why: it is what PATTERN-child-processes asks.
<!-- /lym:ruling parent-d2197f -->

<!-- lym:ruling parent-74f916 -->
- Ruled by parent on 2026-12-18, on finding F4: Option (b): containment covers the pass's own goroutine; Open risks states that a recovered panic can leave hub locks held until the dobby restarts and that a panicking run is retried each probe tick. Containment for started goroutines goes to a follow-up note. Why: the narrower reading inside the closed scope.
<!-- /lym:ruling parent-74f916 -->

<!-- lym:ruling parent-b2249a -->
- Ruled by parent on 2026-12-18, on finding F6: Option (a): accept the hold, stated in Open risks and the dobbyengine doc. A bound on the hold goes to a follow-up note. Why: a pass mostly hands work to the child's own driver, so the hold is short in practice, and a re-exec mid-pass would cut a pass short.
<!-- /lym:ruling parent-b2249a -->
