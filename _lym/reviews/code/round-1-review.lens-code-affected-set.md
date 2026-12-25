```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. I traced what the diff changes and checked everything that calls, reads or describes it.

**List: per change, the set found**

1. **`sharedFarmFlags` gains `ownToolchains`.**
   - Its callers are `farm_integration_linux_test.go:88` and `farmRig.startServer` at `farmrun_integration_linux_test.go:751`. Both are updated, and `go vet` of the package passes. Covered.
2. **`farmSharedDir.fill`.**
   - Its users are `farmToolchains`, which sets it, and `farmCaches`, which leaves it nil and is guarded. Covered.
3. **The shared toolchain parent starts with a link to Go.**
   - **Go rigs:** the listener life cycle, lease and peer-link flows, plus `TestFarmListenAuthenticatesTheFarm`. None asserts that a toolchain is sent. A search for the listener's and server's log lines ("sending a farm this machine's toolchain distribution", "keeps a toolchain distribution") found no test that reads them. Covered.
   - **.NET and Python rigs:** they use the same parent without `ownToolchains`, and only Go is prefilled. Their toolchains are therefore still sent, and `awaitProvisioned` and the umask 077 comment still hold. The behaviour is covered; one comment is not (finding 2).
   - **`AnOwnUserRunnerTakesRunsOverThePeerLink`:** it passes no shared flags and has its own toolchain parent, so it is unaffected. Covered.
   - **Flag docs:** `lymnet/farmwire/pairing.go:46` and `lymnet/farmserve/modes.go:211-214` are still true. Covered.
   - **`heavytree_test.go`:** the limit and weights are unchanged, and no comment mentions the toolchain send. Covered.
   - **Pattern files:** a search of the `PATTERN-test-*` files for "toolchain" found nothing. The link goes through `fslink.CreateDirLink` and the directory through `lymtemp`, as `PATTERN-lym-files` asks. Covered.
4. **`farmRig.ownToolchains`.**
   - It is set only in `TestFarmWorktreeFlowsOnOneLiveFarm`, before `startFarm`. The `startServer` doc is updated, and the now false "paid once" comment in the lease test is removed. Covered, apart from finding 2.
5. **`w.exits.Wait()` in `TestUntilStop_EnvelopeCurrency`.**
   - Its other user is the `newWaitWorld` cleanup, and waiting twice is safe. Covered.
6. **The study's outcome.**
   - The report preamble and the index entry change together, both say `open`, and they agree. The item names its slug, and the report's body is untouched, as `PATTERN-research-preamble` asks. No other doc cites the study. Covered.
7. **Declared PATTERN changes, stencils and `Pattern-Departure:` trailers.**
   - None is declared or present, and none is needed.
8. **Commit messages.**
   - Neither claims a figure. The race fix lacks its trailer (finding 1).

**Findings**

1. **MEDIUM, `consistency`: commit `29c62d0c1` (`internal/shedverbs/loopwait_test.go:352`).**
   - **Summary:** the race fix carries no `Root-Cause:` trailer, and no other commit in the range does either.
   - **Evidence:** `git log` with `%(trailers)` over the range prints no trailer for either commit. `docs/overview.md:1883` says "the fix's commit carries a `Root-Cause:` trailer that the `Code-Review` perch checks", and the rubric makes its absence a finding when a decision record alone asks for a bug fix. The commit body does state the cause in prose.
   - **Fix:** `--amend` is refused, so put the trailer on a new commit in the range. It should name the defect: the test looked for the pid file after the waiter returned on the envelope, which the loop writes before it removes that file.

2. **NIT, `consistency`: `internal/gatecli/farmrun_integration_linux_test.go:156-157`.**
   - **Summary:** the `ownToolchains` comment says "It must be set to have the listener send its toolchain", which holds only for Go.
   - **Evidence:** `linkInstalledGo` (lines 110-116) links Go alone. The .NET rig (`farmdotnet_integration_linux_test.go:183-190`) and the Python rig (`farmpython_integration_linux_test.go:219-221`) leave the field unset, yet their listeners send their toolchains, since `sendsToolchain` (`lymnet/farmcaller/provision.go`) sends whatever the farm's Hello lacks.
   - **Fix:** say "to have the listener send this machine's Go".

**Tool calls (2)**

- A search of the pattern files, test kits and docs for the toolchain send, its log lines, the study's name and `Root-Cause`, plus the rest of the own-user flow in `farmpeerlink_integration_linux_test.go`. My context had only part of that flow and no search for those log lines or the trailer rule.
- The head of `heavytree_test.go` and a search of the test pattern files for shared-farm wording. My context held neither the unit weights' comments nor those files in full.

I created no throwaway repository.
