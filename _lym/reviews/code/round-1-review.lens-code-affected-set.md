```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I mapped what calls, reads or asserts it and checked whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered:**

1. **`lymbin.CopyExecutable` added; `InstallFarm` and `PutFirstOnPath` now stream the copy.**
   - Signatures and returns are unchanged. Every result is still mode 0o755 in a fresh `TempDir`.
   - Callers in other packages (farmserve, farmlisten, loomshed, websterengine and webstercli tests) are unaffected. Covered.
   - `CopyExecutable` has three call sites, all in gatecli tagged tests (`farmrun`, `pair` twice). That fits the `lymbin` package doc's "Only tagged test files may call it" (`internal/testkit/lymbin/lymbin.go:9`). Covered.
   - Under the Testkit Invariant (`pattern/PATTERN-test-isolation.md:188-199`), `lymbin` adds only an `io` import. It spawns no new process, so its `os/exec` exemption is not widened. Covered.
   - The `ForkLock` use stays inside lymbin (`lymbin.go:279-280`), the same site the old `InstallFarm` used. Covered.
2. **`holdHeavyTree` added to `startGate`, `newFarmRig`, `startRunner`, `TestFarmListenAuthenticatesTheFarm`, `TestStartScriptInstallsAndStartsTheServer` and `TestFarmPair`.**
   - Indirect callers of `startGate` are `runGate`, `startCappedGate`, `detachRig.call`/`cardCall`, `scopesHub.gate`/`real` and `dotnetfixture`. All of them pass the calling test's own `t`, so the per-test and nested rule applies consistently. Covered.
   - No doc, stencil or fixture describes these helpers. Covered.
   - `PATTERN-test-speed` (`pattern/PATTERN-test-speed.md:232`): the tests keep `t.Parallel`, and the bound is a test-file package variable, not a production duration. Covered.
3. **Failure messages extended with the gate output or stderr** (`farmrun`, `farmroute`). Nothing reads these strings. Covered.
4. **`TestFarmRunMatchesLocal` waits for an empty farm.** It reuses `waitFarmStatus` and `farmStatusDoc` without changing them. Covered.
5. **Repository rules and commit messages.**
   - The directive declares no PATTERN changes, and the diff touches no `PATTERN.md` or `pattern/` file. Nothing to land.
   - The diff changes no stencil.
   - The range carries no `Pattern-Departure:` or `Loosened-Check:` trailers. None is needed for this lens: no assertion was removed or widened, only messages were extended.

**Findings:** none.

Tool calls:
1. Read lines 188-200 of `pattern/PATTERN-test-isolation.md`, grepped the repo for callers of `InstallFarm`/`PutFirstOnPath`/`CopyExecutable` and for `ForkLock`, and read the `lymbin` package doc. My context held neither the callers outside gatecli nor the package doc's caller rule.
