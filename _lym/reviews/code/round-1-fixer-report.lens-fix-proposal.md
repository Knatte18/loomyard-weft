```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out, looking for cases where a proposal is wrong or breaks something else.

**1. LOW: F5, removal of the stamp check from `writeRelease` (`tools/deploy/release.go`)**
The proposal assumed the installed file is always a copy of the checked one, and concurrent deploys can break that.
- **Evidence:** `HoldDeployLock` takes the lock shared, "so that deploys running at once each hold it" (`internal/netstate/netstate.go`).
- **Case:** deploy A installs, then deploy B, run from another checkout into the same Go bin directory, renames its `lym` over `dest`. A's `writeRelease` then hashes B's binary and signs it under commit A with A's plugin.
- **Before and after:** the removed `builtRevision` check on the installed file refused this. Now the release is signed, every receiver's probe refuses it, and its newer serial can replace B's good release.
- **Likelihood:** the window between install and hash is small.
- **Possible change:** `writeRelease` hashes `built`, not `dest`, so the manifest always describes the binary of its own commit. Keeping a stamp check on `dest` also works.

**2. LOW: F3, `--host local` (`tools/deploy/signeddeploy.go`, `runReleaseGate` and the comment above `releaseGate`)**
`--host local` does not stop every listener start from the temporary binary.
- **Evidence:** `internal/gatecli/run.go:242-261`. With the farm on and `gate.farm.listen` empty, `MayStartListener` is false, so the `else if MayJoinFarm` branch runs without looking at the host.
- **Chain:** `joinFarmInBackground` (`farmssh.go:735-767`) calls `startDetachedFarmVerb(..., "pair")` from the running executable, and `pair` starts the hub's listener (`pair.go:153`).
- **Case:** no `lym` installed, farm on, hub not yet paired, and the machine has a farm to pair with. A detached pair run and its listener then start from the build directory, which the deploy deletes. That is the F3 defect again.
- **Likelihood:** narrower than the case F3 covered.
- **Possible change:** skip the join when `--host` is `local`, or record this case as still open in the report.

I found nothing wrong in the F1, F2, F4, F6, F7, F8 or F9 proposals.

Tool calls:
- Read `internal/gatecli/farmlink.go` and grepped `MayStartListener`/`MayJoinFarm` in `lymnet/farmcore`: my context had only the call sites in `run.go`, not the predicates.
- Grepped `joinFarmInBackground` in `internal/gatecli`: its body was not in my context.

I created no throwaway repository.
