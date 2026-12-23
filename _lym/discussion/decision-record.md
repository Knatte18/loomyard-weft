## Goal

```markdown
## Why

`docs/research/wait-process-live-after-figures.md` measured the long-lived lym processes on build `2cf93d863`, after the loop fold and the object-cache bound.
Still heavy for a CLI with no graphics:

- a waiting `loom step` holds about 150 MiB and does not fall while it waits, so it is not the object cache;
- the dobby and the board worktree pusher grow back to about 210-220 MiB within two minutes of work;
- `gate test --gate card` holds 166-170 MiB while it waits on its detached run, where `gate test --wait` and `gate run-detached` fall to about 40 MiB.

## Scope

- Take a heap profile of a waiting `loom step`, of the dobby and of the board worktree pusher while they work, and name what each keeps live.
- Cut what they keep live that the wait or the next pass does not need: drop it before waiting, load it per pass, or move the work into a short-lived child.
- Make `gate test --gate card` release what it loaded before it waits on its detached run, as `gate test --wait` does.
- Each long-lived kind gets a heap bound in a test that fails if it grows back.

## Measure

State the anonymous memory of each kind before and after in the change description, read from `/proc/<pid>/smaps_rollup` at the same point of its work.
No second measurement after hours: the profiles name the cause.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-20): Heap evidence from a hook and fixtures; before figures only

Decision: Plan 1(a)-(d) is allowed: add a SIGUSR1 hook so a waiting lym process writes its heap profile and MemStats beside its log; find what each kind keeps live from code plus tier1 fixture tests that drive the suspected holders, one lym gate test --gate darn-write <pkg> -- -run <test> call per package, at most 4; the cuts follow from those and the same tests carry the heap bounds. The change description gives before figures read from the live processes now, and states that after figures and live profiles come from the operator after install. Cut the pusher's work wherever it runs; leave runpusher's process layout to dobby-pass-wave-c21aa2-decisions.

Rationale: A live profile needs a new build installed on Neve, which a run must not do against the live hub; fixture profiles of the suspected holders are the closest evidence a run can make, and the hook lets the operator take the live profiles after install.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - change-description-unmeasured-claims (class consistency, severity MEDIUM, open in rounds 1)
  - dobby-pusher-working-memory-not-cut (class scope, severity MEDIUM, open in rounds 1)
  - gate-front-release-untested (class scope, severity MEDIUM, open in rounds 1)
  - heap-reports-never-swept (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
