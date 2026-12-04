# Farm: .NET test projects fail to restore (NU1301) from the sent package set

`farm-dotnet-test-restore-nu1301` · Note · bug, farm, dotnet

Imported from [issue #389](https://github.com/Knatte18/loomyard/issues/389).

## What happened

A .NET solution's fast tests were run on the farm with `dotnet test`, which restores and builds within one command.
`dotnet` started, and the `src/` projects restored from the packages the farm sent.
Every test project then failed to restore, the run exited 1, and no test ran:

```
NU1301: Unable to load the service index for source https://api.nuget.org/v3/index.json
Resource temporarily unavailable (api.nuget.org:443)
```

The same tree passes all its tests when run locally.

## Why it is abnormal

A farm run has loopback networking only, so a restore that needs a package absent from the sent set cannot complete.
The sent set did not cover what the test projects need, and every later farm run of the same tree stops at the same step.
No farm run of such a solution reaches the build, so farm build time cannot be measured either.

## What to do

Find which packages the test projects' restore asks the network for, and send them beside the others.

Provenance: task `farm-dotnet-warm-tree`, note `loom-halt.md`.
