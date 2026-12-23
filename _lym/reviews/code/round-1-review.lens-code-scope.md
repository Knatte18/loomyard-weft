```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the board entry's goal points (code-scope lens). The record has no `Added after Discussion` entries.

**Per change: the decision it traces to**

| # | Change | Traces to |
|---|---|---|
| 1 | `signedDeploy.run` / `installAndSign`: build, gate, check, then sync, install, sign, start listeners (`tools/deploy/signeddeploy.go`) | What to change, steps 1-4 |
| 2 | Build into an `lymtemp` directory, then `copyExecutable` through `installBinary` | Step 2, and step 4's "the binary built in step 2" |
| 3 | `lymForGate`: the installed `lym`, or the built one when none is installed | Take care, first point |
| 4 | Reworded gate-failure error: nothing was installed, plus a way forward | "Its error says that nothing was installed, and names the way forward" |
| 5 | That error's extra clause, remove the installed `lym` if it cannot run the gate | Same point, resting on "With no `lym` installed yet, the one built in step 2 runs it". Traced; its safety is outside this lens |
| 6 | `checkUnmoved` compares HEAD before the install; the check leaves `signRelease` | "The deploy checks again before step 4 that `HEAD` still names the commit" |
| 7 | `checkUnmoved` also refuses a tree that became dirty | Forced by change 1: the plugin sync now reads the working tree after the gate, long after the first clean-tree check |
| 8 | Deploy lock held only in `installAndSign` | Take care, deploy lock |
| 9 | `main.go` split: `deployProduction`, `buildAndInstall`, `buildInto`, `reportInstall`, `warnOfOtherLyms` | Forced by change 1: two paths share the steps |
| 10 | `syncPlugins(root, home)`, `readHubFarms(stateDir)`, `writeRelease(…, lym, …)` signatures | Forced by changes 1 and 13: the test runs the flow on a fixture machine |
| 11 | `doc.go`, `docs/gate-farm.md`, `docs/overview.md`, `PATTERN-test-speed.md` | Limits, texts |
| 12 | `farmdoc.go`, `lymdirs/dirs.go`, `PATTERN-lym-files.md` lock wording | Limits, texts; forced by change 8 |
| 13 | `signeddeploy_test.go` | Limits, tests |
| 14 | `releasesource_test.go` and the two moved-HEAD rows of `TestSignRelease` removed | Forced by changes 6 and 13; the flow test covers them |

No change traces to nothing.

**Per decision: the changes that build it**

- Step 1, present checks: kept in `deployProduction`.
- Step 2, build outside the Go bin directory: 2.
- Step 3, release gate on the commit: 1, 3.
- Step 4, sync, install, sign, listeners only when green: 1, 2.
- A failed gate leaves the machine as it was, and the error says so: 1, 4, 5.
- HEAD checked again, with a "deploy again" message: 6. Exit 0 on a moved HEAD is kept from before; the entry does not set the exit code.
- Gate call leaves the listener and config alone, and the tests build the new `lym`: 3. The change description states the code check.
- Lock from just before the install: 8.
- `awaitsOnlyTheRelease` left alone and named: `lymnet` is untouched, and the change description says it is still used, though rarely.
- No-key and `--dev` as before: 9. Same steps and output. Only the order of early failures moved: the destination and the key are now resolved before the plugin sync.
- No new flag or config key: none added.
- Tests for red and green gate: 13.
- Update the texts that describe the order: 11, 12, but incomplete (findings 1 and 2).

**Findings**

1. **LOW, scope, `internal/netstate/netstate.go:40`.** The deploy lock's own docs still describe the old hold.
   - They say the lock is one "that a running production deploy holds" and that it "says a production deploy is running".
   - A signing deploy now runs its whole build and gate without the lock, so a free lock no longer means that no deploy is running.
   - The diff updated the same fact in `internal/lymdirs/dirs.go:307` and `pattern/PATTERN-lym-files.md:96`, but not here.
   - Evidence: `internal/netstate/netstate.go:2` and `:40`, `internal/netstate/doc.go:4`, `tools/deploy/signeddeploy.go:84`.
   - Fix: say the lock is held while a production deploy installs and signs.

2. **LOW, scope, `internal/gateslot/template.yaml:39`.** Several texts on when the release gate runs still give only its place before the signing.
   - They say it runs "before it signs a release", and two add that the deploy "signs none" when it fails. This is still true, but it omits that the gate now precedes the install and that a failure installs nothing.
   - The entry asks to update the texts that describe the order, and the diff did so for the same sentence in `pattern/PATTERN-test-speed.md:72` and `:101`.
   - Evidence: `internal/gateslot/template.yaml:39`, `internal/gateslot/tiers.go:202`, `internal/gateslot/keynames.go:145`, `internal/gateslot/doc.go:212`, `internal/farmlive/doc.go:7`, `docs/benchmarks/running-tests.md:42`, `pattern/PATTERN-test-speed.md:17`.
   - Fix: say "before it installs anything" in each, and "installs and signs nothing" where the failure is described.

Comments in `lymnet/farmcore/route.go` are not raised, since the entry leaves that package to another task.

Tool calls: none. Throwaway repositories created: none.
