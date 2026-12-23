```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (fix-code-correctness lens).

**LOW: `tools/deploy/release.go` `writeRelease`, with the stamp check moved to `checkBuiltStamp`**

Nothing now checks that the binary `writeRelease` hashes is stamped with the commit.

- `HoldDeployLock` takes the lock shared, "so that deploys running at once each hold it" (`internal/netstate/netstate.go`).
- Take deploy A at commit X and deploy B at commit Y. If B renames its `lym` over `dest` between A's `installBinary` and A's `FileSHA256(lym)`, A signs a manifest with commit X and the digest of Y's binary.
- A's serial can be above B's, so the bad release stays.
- Before the fix, `signRelease` read the stamp of the installed file and refused this.
- The review's premise, "the installed file is a copy of the checked one", does not hold for this case. The window is narrow.
- One change that closes it: hash `built`, which `installAndSign` already has, instead of `dest`.

**LOW: `tools/deploy/signeddeploy.go`, the comment "A call that may use the farm starts a listener from its own binary…" and `--host local`**

`--host local` does not cover every listener start.

- In `internal/gatecli/run.go`, `ensureFarmListener` is skipped for a local host. The `else if farmcore.MayJoinFarm(listener)` branch calls `joinFarmInBackground` whatever the host is.
- That branch runs when the farm is enabled and the hub has no listen address (`lymnet/farmcore/listener.go:40`). It pairs the hub, and pairing starts a listener (`internal/gatecli/pair.go:153`).
- So on an unpaired signing hub with no `lym` installed, the built `lym` in the temporary directory can still be the one that pairs.
- I did not read past the lock and stamp in `joinFarmInBackground`, so whether the spawned process is its own executable is unverified.

**Checked and holding:**

- **`releaseGate` signature:** the callers in `main.go` and the test match it.
- **Argument order:** the F2 format arguments are right.
- **`deployStale` re-read:** `readDeployState` calls `runningLymBuild` again, and Go's `os.Executable` trims " (deleted)" on Linux, so it reads the newly installed file.
- **`--host local` on a keep-off machine:** `BarHostLocal` keeps the runs on this machine.
- **Red checks:** the parent's runs showed the new and changed tests failing with the F1, F3, F4 and F5 code broken.
  No test fails if `run` stops calling `checkBuiltStamp`; I do not count that as a finding under the test-economy rule.

Tool calls made:

1. Read `internal/gatecli/farmlink.go` and grepped `MayJoinFarm`/`MayStartListener` in `lymnet/farmcore`: my context had neither.
2. Grepped `joinFarmInBackground` in `internal/gatecli`: my context showed only its call site.

No throwaway repository was created.
