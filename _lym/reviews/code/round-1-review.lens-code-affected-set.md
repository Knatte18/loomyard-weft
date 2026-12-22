```yaml
lens: code-affected-set
outcome: reported
```

Task restated: as the code-affected-set lens, I checked everything the diff's changes force outside the lines it touches (`c0bd9b424..HEAD`).

**List: change, set found, covered or not**

1. `CodeRunConfinement` and its helpers in `shuttleengine` are deleted. No caller or mention remains in Go or, by name, outside `docs/research` and `docs/benchmarks`. Covered.
2. `hubgeom.CodeRunConfiner` is deleted. The callers in driftcli, loomcli, webstercli, hardencli and webstergeom are updated. `TentAccounts` keeps live callers in battencli, loomcli and reedcli. Covered.
3. The `websterengine.Geometry.CodeRunConfinement` field is removed. `recordbatch.go`, the loomcli wiring test and envkit's nil map are updated. Covered.
4. The confinement parameters and fields are removed from cardverify, driftengine, sourceformat, unusedimports, languageconfig, gaterun, gateslot and gatecli. Callers, tests and package docs are updated. The gatecli helpers that remain serve `farmattempt.go`. Covered.
5. `tenting.LineWithEnv`, `TentNames` and `RowTentSettings` are changed or removed. `agentcache.go` and `machinecli/restorebytes.go` are updated. Covered.
6. The `rename_tool_missing` message has lost its tenter cause. The stencil and its two webstercli producers agree. Covered.
7. The `shuttle.tenting` description is updated in the template, README, `docs/overview.md`, `docs/languages.md`, `docs/tenter-network.md` and the package docs. Covered.
8. PATTERN docs: `PATTERN-strand-broker` and `PATTERN-tent-git-writes` are updated. The tent passages in `PATTERN-gate-farm` and `docs/gate-farm.md` concern tented sessions' calls and stay true. Covered.
9. The code-run start inside a tent is removed. The docs that used it as their reason are only partly updated. **Not covered**, finding 1.
10. The code-run callers of `checkStart` are removed. The parameter that told them apart remains. **Not covered**, finding 2.
11. Commit messages: neither commit carries a trailer, and I saw no declared PATTERN change that failed to land.

**Findings**

1. **LOW, consistency**, `internal/tenting/tenting.go:328-331` (`ForAgent` doc) and the package doc near line 7.
   - Summary: both still explain a start inside a tent by the code a session starts there ("Code a session starts there thus reads and writes nothing of the session account's config directory"). lym no longer makes that start. The diff reworded the same reason on `emptyAccountDir` and `declaredGitShimDir` but missed these two.
   - Evidence: `internal/tenting/tenting.go:328-331`.

2. **LOW, consistency**, `internal/shuttleengine/tenter.go:117`.
   - Summary: the `stopped` parameter now has one value. Both `checkStart` calls and both `checkGuardedLinks` calls pass `sessionStartRefused`, and no test passes another. It is still threaded through `refusedStart`, `primeRefusal`, `nodeConfigRefusal` and `tentCredentials.refusal`. The code-run start was the other value, so this is leftover of the cut.
   - Evidence: `internal/shuttleengine/tenter.go:35-36,117,191,198,209,386,555,711,744`; `accountlinks.go:89`; `tentcredentials.go:89`.

**Unverified, not a finding**
- The inside-a-tent branches of `forAgent` (`emptyAccountDir`, `emptyLoginFile`, the `sessionOwner` plumbing) may have lost their last production caller. `claudecli/machine.go:351` refuses inside a tent. I did not establish whether a launch or revival can still resolve a confinement there.
- My last search for "tent" wording in hardenshed, languageconfig, langtable, loomcli, loomshed, sourceformat, unusedimports, verifytree, webstercli, websterengine, hubgeom, machinesetup, lymdirs and lymtemp was cut off before I saw its results. For those packages, the coverage above rests on the diff and the symbol searches.

No throwaway repository was created, and I ran no test.

**Tool calls**
1. Grep for tent wording in docs, YAML and the touched packages: the earlier `docs/*.md` search was cut off. This output was also cut, at hardenshed.
2. `internal/tenting/export_test.go` and a grep for the users of its helpers: not read before. `ForAgentUnder` and `agentCacheUnder` still have users.
3. Grep of `pattern/`, `docs/tenter-network.md` and `lymnet` for tented runs, and for leftover deleted names: not searched before. No deleted name remains.
4. Skill `scribe:conversation`: a session hook asked for it after compaction.
5. Skill `scribe:prose`: same hook.
6. Grep of `checkStart` and its `stopped` plumbing, plus the in-tent paths and the rest of call 1: the second `checkStart` caller was unconfirmed. Only the `checkStart` part was visible in the output.
