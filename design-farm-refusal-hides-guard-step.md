# Farm placement refusal names tier0, not its guard or vet step

`farm-refusal-hides-guard-step` · Note · bug, gate, farm

Imported from [issue #549](https://github.com/Knatte18/loomyard/issues/549).

While no farm was connected to the farm listener, the `darn-write` verify gate of `Darn-Write` counted the placement failure as a failed verify attempt.
It re-prompted, ran a cold fixer that had nothing to fix, and used all three attempts within minutes.

The verify output:

> gate test: tier0 waits for a listed peer that can take it: a start of the farm's server over SSH began at <time>, and no farm has dialled since: a farm is expected to dial the listener soon
> gate test: the call's host is farm, and no listed peer can take tier0: the peer <peer>: no farm is connected to the farm listener

The fixer's reply:

> Nothing fixed: the report lists no code, test or lint failure, and I changed and committed no file.

The gate then logged `loomshed: verify gate failed` with `attempt=3 exitCode=1 runnerCrash=false memoryPressure=false`.

This is abnormal because an infrastructure fault is no finding about the change:
no fixer can mend it, and it spends the gate's attempt budget.

The same output also says `tier0 is covered by tier1 and not run separately` and `tier1 is carried, so it ran no test`, yet the call fails on placing `tier0`.
If the part that needs a host is the vet or guard run of `tier0`, the message should say so;
if nothing of `tier0` is left to run, the call should need no peer.

What to do: classify "no listed peer can take the tier" as an infrastructure fault that spends no gate attempt and starts no fixer,
and wait for or retry the farm while its start is still in progress.

Provenance: heddle-launch-la-followup-a3d1c9/loom-halt-2.md
