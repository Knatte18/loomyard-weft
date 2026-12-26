# Run the finalize gate on this machine when the farm is gone

A `--gate finalize` call with no `--host` waited on farm peers alone unless `beam.gate_host` was `local`.
With the farm down, the landing gate failed with a farm fault and nothing could land until the farm was back.
A farm that is down must not stop the gates,
so under `auto` or `farm-first` such a call now falls back to the caller's machine, waiting two minutes at most.

## What changes

- Under `beam.gate_host: auto` or `farm-first`, a finalize call with no `--host` places its tier runs as `farm-first` does.
  It prefers a farm with a free slot, under `auto` too.
- The whole call waits at most `farmcore.FarmFirstWait` (two minutes) for a peer expected back, and then runs here.
  All its tier runs and their reruns count against that one bound.
- A farm attempt that ran nothing, or that the farm failed, goes to a connected peer first, and here when none takes it.
- A rerun on a peer that is itself a farm fault is run once more here.
  So is a passing rerun whose skipped tests cannot be selected on their own.
- Every `farm-first` run that stays here because no peer takes it, finalize or not,
  now says that the farm is gone or takes no run, how long it waited for a peer, and why.
- A finalize call under `auto` or `farm-first` is no longer refused when the .NET restore on the caller's machine fails,
  or a lock or assets file of the worktree cannot be read.
  It runs here and prints the errors, as other calls with those settings do.

Unchanged: a call placed by `--host farm` or `beam.gate_host: farm` waits on peers alone and never runs here,
and a language row this machine keeps off never runs here.

A farm fault is still no verdict on the code.
The landing code is not changed: it keeps its lock and retries for a farm fault the fallback does not settle.

The new logic is mostly in `internal/gatecli/farmfallback.go` and `internal/gatecli/farmroute.go`.
`rerunOnPeer` can now end in a rerun on this machine,
and `rerunAfterFarm` can take over slots that the placement already holds.

## To check

- A farm lost in the middle of a finalize run, with no peer left, should end in a rerun on this machine
  (`rerunOnPeer` in `internal/gatecli/farmroute.go`).
  The added test scripts a farm that is gone with no wait.
  Check by hand the case of a peer expected back, where the rerun waits out what is left of the bound and then runs here.
- A finalize rerun on a peer that passes but skipped tests that cannot be selected
  should be rerun here, not reported as a failure of the code (`runFarm` in `internal/gatecli/farmroute.go`).
  No added test covers this case.
- No run against a real farm that is switched off is recorded.

## Merge danger

**Door:** two-way
**Blast radius:** gate
