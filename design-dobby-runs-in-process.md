# The dobby drives its runs in its own process, not one batten process each

`dobby-runs-in-process` · Task · enhancement, dobby, batten

Depends on: [`dobby-death-unnoticed`](design-dobby-death-unnoticed.md), [`beam-stop-strands-runs`](design-beam-stop-strands-runs.md)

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
