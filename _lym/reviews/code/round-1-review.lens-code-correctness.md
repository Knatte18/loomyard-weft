```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each branch and function the diff adds or changes, running a concrete input through each.

**Per-branch list**
- **`farmBar`, new `case e.plain`** (`internal/gatecli/farmroute.go:143`). Input: the farm on with a listen address set, `plain` true, `placeOn` "", no args, no checkout, a non-nil pool and a go-json tier. Result: the plain-worktree reason, so `runGreenAware` sets `onFarm` false and never calls `placeTier`. Correct.
- **The same branch with `--host farm`.** `request.host` is farm and `placeOn` stays "" because `run.go:199` never sets it in a plain worktree. The plain case returns its reason, `asksForFarm` is true through `request.host`, and `run.go:617` prints "runs on this machine, not the farm: the call runs in a plain git worktree…". Correct.
- **The same branch with `--host local`.** `placeOn` is "", so the `GateHostLocal` case misses and the plain case returns. `asksForFarm` is false, so nothing prints. The tier stays local. Correct.
- **The same branch with the farm off, `Enabled` false.** The first case returns `gate.farm.enabled is false`. That is still a bar, so the tier stays local. Correct.
- **Ordering against checkout, overlay and inherited.** With a checkout or an overlay together with `plain`, the earlier case's reason wins. With an inherited slot together with `plain`, the plain reason wins. Every one of these is a non-empty bar, so placement does not change and only the printed reason differs. Correct.
- **`plain` false**, every existing row. The new case is skipped and the old order is unchanged. Correct.
- **`runTest` wiring `plain: plainRoot != ""`** (`run.go:171`).
  - `loadGate` sets `plainRoot` only on the `hubOfRepository` found path (`gateload.go:54`), and returns "" for the hub, outside a hub and on every refusal.
  - `-C &lt;plain&gt;` from a hub worktree resolves `dir` to the plain worktree, so `plain` is true.
  - The detached runner and `RunGate` both re-enter through `runTest` and `loadGate`, so they get the same wiring.
  - The lint-only `execution` at `run.go:103` runs no tier and never reaches `farmBar`.

  Correct.
- **Every path to a farm lease.** `placeTier`, `runFarm` and `rerunOnFarm` are reached only from `runGreenAware`, after the `bar == ""` check at `run.go:615-619`. `rerunAfterFarm` takes local slots only. No path bypasses the bar. Correct.

**Findings:** none under this lens.

One point outside my lens, for the handler: `farmBar`'s doc comment (`farmroute.go:128`) justifies the bar with "a farm run ships the tree of a worktree of the hub". The code does not bear that out: `runFarm` builds `worktreeTree{root: e.request.root}` (`farmroute.go:246-248`), and `request.root` is `plainRoot` in a plain worktree (`run.go:76-77,109`). So a farm run from a plain worktree would ship the plain worktree's own tree.

No throwaway repository created.

Tool calls:
1. Read `detachrun.go` `runDetached`, `rungate.go` `RunGate` and `detachfront.go`'s spawn and dir lines, to confirm that the detached and in-process gate paths re-enter `runTest` and `loadGate`. My context did not hold those call sites.
