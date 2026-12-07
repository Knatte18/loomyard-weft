```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that each way forward the fix added can be carried out and leads to progress (fix-way-forward lens).

Ways forward the fix introduced:
1. D2 and D17: on a farm hub, a call with `--host local` makes the worktree's `node_modules`. This works: `hostFlag` with `beamsetting.GateHostLocal` keeps every tier local (`internal/gatecli/farmroute.go:30`, `internal/beamsetting/beamsetting.go:111`), so a local tier with `shared_build` reaches `runBuild` in the worktree.
2. D10: when the worktree root has no `node_modules`, red-first runs `gate.build` once on this machine in the worktree, then links it. This works: the red-first checkout stays local (`BarCheckout`, as the review states), and `runBuild` already runs the hub's build in the dir it resolves against a root. On a fresh worktree the D2 guard fails because no hidden lock exists, so `npm ci` runs and makes the directory.
3. D10: a failed build ends the check with the build's failure. Fixing what the build reports is the step, and the next call runs the build again because the directory is still missing. A partial install leaves no `.package-lock.json`, so the guard reinstalls.
4. D10: a build that makes no `node_modules` ends the check with "a `gate.build` that installs the lock, as D17's hub doc gives it". D17's bullet now carries D2's guarded command, so the step points at a concrete command.
5. D10 for Python: when the root has no `.venv`, the check runs the build in the worktree, or names "a `gate.build` that makes it, as `docs/python-hub.md` gives it". That doc's build (`uv venv --relocatable --allow-existing .venv …`) makes the root `.venv` that `linkVirtualEnvironments` then finds.
6. The D2 guard always moves forward. A lock touched by `git checkout` is newer and reinstalls, and an unchanged lock keeps `node_modules`. If npm writes no hidden lock, the stated fallback is a reinstall on every call.
7. The tests the fix added are all reachable:
   - The new D10 criterion uses a stand-in `gate.build`, which needs no Node.
   - The D14 criterion's added checks (the hidden lock is no older than the lock, and a second build keeps `node_modules`) run inside the existing real-npm test.

Findings:

- LOW. The changed text is the D10 acceptance criterion "a `typescript-checkout` run whose worktree root holds no `node_modules`, its tiers placed on the farm, …". Farm placement has no effect on the case under test, because the red-first checkout runs locally whatever the tiers' placement (`BarCheckout`, cited in the review's F1 issue). The phrase asks the test to set up farm placement, which it can neither observe nor need. What reaches the missing-directory branch is the worktree having no `node_modules`. The criterion could say "as a fresh worktree of a farm hub has" in place of "its tiers placed on the farm", so no test needs a farm stand-in to meet it.

Further tool calls: none.

Throwaway repositories created: none.
