```yaml
lens: fix-claims
outcome: reported
```

I checked every claim the fix added or rewrote against the code at HEAD. Three are overstated; none rests on code that disproves it.

Claims that hold:
- **Concurrent calls:** calls with different words run as separate runs. The key hashes the verb, the run directory and the words (`internal/gatecli/doc.go:877`).
- **The guard runs:** `gate.build` runs through `gaterun.NewShellChild`, which uses `sh -c`. POSIX sh, dash included, supports `{ …; }` and `test -nt`. The parse `({ guard; } || npm ci) && npx tsc` is what D2 intends.
- **Python `.venv`:** `linkVirtualEnvironments` skips a `.venv` the worktree lacks (`internal/gatecli/redfirstpython.go:221-223`).
- **Local versus farm build:** a tier placed on this machine runs the build locally, and a farm-placed tier sends it to the farm through `farmBuild` (`internal/gatecli/farmroute.go:483-489`).

Findings:

1. **LOW** — D2: "On a hub whose vitest tiers run on the farm, the worktree's `node_modules` comes from D10's red-first build or from a call run on this machine with `--host local`."
   The list of sources is incomplete. A local rerun after a farm attempt also runs `runBuild` in the worktree when the tier has `shared_build` (`rerunAfterFarm`, `farmroute.go:~612`; `rerunOnLocalSlots`, `farmroute.go:~468`). So a farm hub's worktree can also get `node_modules` from a budget rerun or a rerun after a farm attempt. The sentence reads as if only these two sources exist.

2. **LOW** — D10's new Python paragraph: "That build is what gives a Python worktree with no `.venv` an environment today".
   Today the checkout's build runs in the checkout: `runBuild` resolves `dir` against `e.request.root` (`internal/gatecli/build.go`), which red-first replaces with the checkout. So the build gives the red-first checkout an environment, not the worktree, and the worktree still has no `.venv` afterwards. Something like "gives a red-first run of a worktree with no `.venv` an environment today" would be accurate.

3. **LOW** — D2's lock-change bound: "a red-first test file that then fails to load reads red by D10 step 2, so its red-first check passes falsely".
   This wording came from the reviewer. It reads red only when vitest records a failing testsuite or testcase for the file. D10's own bound says a file recorded neither way reads unjudged by step 3, and the arbiter's fact (4) says the same. "Can read red" would match D10.

No throwaway repositories created.

Tool calls:
- Read `internal/gatecli/build.go` lines 25-75 and grepped for the shell invocation. My context did not show how `gate.build` is run, which decides whether `{ …; }` and `-nt` work.
