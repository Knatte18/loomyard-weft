# Cut what waiting loom steps, the dobby, the pusher and gate card waits keep live

`lym-long-lived-heap-cut` · Task · enhancement, loom, dobby, gate · draft

Depends on: [`test-cut-dobby-batten`](design-test-cut-dobby-batten.md), [`test-cut-gate-report`](design-test-cut-gate-report.md), [`test-cut-loom-plan`](design-test-cut-loom-plan.md), [`test-fold-runpusher`](design-test-fold-runpusher.md), [`land-notice-missing-on-landing`](design-land-notice-missing-on-landing.md), [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md), [`stale-branch-baseline-halt`](design-stale-branch-baseline-halt.md)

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
