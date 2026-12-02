# Farm update refusals retry and keep each build; tier counts per farm

Three fixes to the gate farm's update path and its per-tier parallel setting.

## Update refusals name a way forward that works

When the farm server could not receive an update or put it in place, it refused the caller's runs.
The refusal told the operator to start the farm again from its shortcut.
That step does not resend the update.
With a server running, the shortcut's start hands its pairing to that server and exits,
so the refused connection stays open and the caller never sends its binary again.

These refusals now lift on their own.
The farm closes the caller's connection after a retry span, `updateRetryAfter` (5 min), and the caller's next connection sends the update again.
The refusal names that time, after the fix on the farm machine: free disk space, or fix the cause of the failed rename.
This covers three refusals in `internal/farmserve/update.go`:
the install directory refuses the temp file, the server's own binary cannot be kept as the previous one, or the new binary cannot be put in place.
`swap` returns the retry time beside the refusal, and `await` closes the connection at it once the update is given up.
None of these refusals is recorded for good, so the retry runs the whole update again.

## The update record keeps each refused build

The install directory's update record held one refused build and its cause, and each refusal overwrote them.
A caller whose build was refused before another build's refusal then met no refusal for its own build.
Its update ran again and was refused again.

The record now holds a list, `refused_builds`, of build and cause pairs, oldest first, bounded by `maxRefusedBuilds` (8).
A build refused again takes its new cause and moves to the end; past the bound the oldest are dropped.
`updateRefusal`, `swap` and `restorePrevious` read and write through `updateRecord.refusal` and `updateRecord.refuse`.

## `gate.farm.tier_parallel` is keyed by farm machine

The key was one map of tier to count, applied to whichever farm the hub held,
so a second farm paired later would take the first farm's counts.
It is now `gate.farm.tier_parallel.<farm machine>.<tier>`.
A tier run on a farm reads the counts under the machine name that farm's Hello names, which `lym gate status` shows,
and falls back to that farm's thread count as before.
`placement` carries the farm view's machine name beside its thread count, through `runFarm` into `farmTierRun`.
The key gets an open-map shape, so `lym config gate --layer machine --set farm.tier_parallel.<farm machine>.tier1=8` reaches one count.
An entry keyed by tier alone, the old form, is refused with an error naming the per-farm form.

## Design decisions

- Of the two options for keying the counts to the farm, the hub-side map with the farm machine as a level was chosen.
  The farm server reads no config of its own: it is set up from the pairing and runs from its install directory.
  A farm-side setting would need a new settings file and a way to edit it on the farm machine.
  The hub map stays a machine-override key under the existing config layers.
- No config reinterpretation ships for the reshaped key.
  It landed in the previous change and no hub file sets it.
  A file that still holds the tier-only form fails to load with an error naming the per-farm form.
- The update record's list takes a new JSON key, `refused_builds`.
  A record written by the previous build keeps its `refused` and `cause` keys, which this build ignores, so it forgets that one refused build.
  Such a build is then refused again at its next update.
- The retry closes only the refused caller's connection.
  That caller's runs are refused meanwhile, so the close cuts none of its work.

## Tests

- `TestUpdateRefusal` gains a row where the record holds two refused builds and the second names its own cause.
- `TestTheUpdateRecordKeepsEachRefusedBuildWithinItsBound` refuses one build past the bound and one build twice.
  It checks the oldest is dropped, the twice-refused build keeps its newest cause, and every other build keeps its own.
- `TestACallerRefusedForAWhileIsClosedWhenTheRefusalLifts` is the earlier test of the swap-bound refusal, now a table.
  Its new row is an update the farm cannot receive, whose caller's connection closes after `updateRetryAfter`.
- `TestFarmTierRun` gains a row where an entry for another farm leaves the thread count, and its rows key counts by farm.
- The gate config table loads counts for two farms and refuses an entry keyed by tier alone.

## Merge danger

**Door:** one-way
**Blast radius:** farm

The update record's format changes, and an older farm server binary, such as the kept previous one, reads it.
A per-farm `gate.farm.tier_parallel` entry written after this change fails the config load of an older build.
