```yaml
lens: code-affected-set
outcome: reported
```

Task: affected-set review (code-affected-set lens) of the change to `recordedHubAccountDirs` in `machineusage.go`. One LOW finding: two comments the diff left untouched now overstate what an area session reads.

**Per change, the set found:**

1. **`recordedHubAccountDirs` returns no directories inside an area (`machineusage.go:116-150`).** It now tells "inside" from `c.areaConfigDir`, not `records.Inside`, and runs the area-hub check whenever it reads the hub record.
   - Its caller `knownHubAccountDirs` (`machineusage.go:103-114`): the code still appends the own `AccountDir`. Its doc comment at lines 103-104 is **not covered**; see finding 1.
   - `accountUsage` doc comment (`machineusage.go:15-21`): covered by the added sentence at line 18.
   - `takeHubReading` and `newestHubReading`: their docs speak of "hubDirs" in general, so nothing went stale. Covered.
   - Callers of `accountUsage` (`accountrenew.go:132`, `accountrow.go:229`, `pickorder.go:327`): the signature is unchanged, so nothing is forced. Covered.
   - Package doc `doc.go:89-97`: covered by the added line 94.
   - File header `machineusage.go:1-3`: says "every hub's per-hub block still counts beside the machine-wide one". It is **not covered**; same finding.
   - `hubregistry.Records.Inside` doc (`hubregistry.go:81-84`): says "no other hub's files are read there". The change makes this true for claudeengine, so the doc stays correct. Covered.
   - `fabriclayout/hubpaths.go:110` and `shuttleengine/worktree.go:26` ("holds the per-hub usage records an older build wrote"): the change doesn't touch what they say. Covered.
   - Tests: `TestClaude_UsageIsMachineWide` subtests. The outside-area subtests run with `areaDir = nil` from `engineWithAccounts` (`accountenv_test.go:41`), so they keep their old path. The new subtest covers the inside case. Covered.
   - New error source: inside an area with a bad area-directory variable, `EngineConfigDir` (`areaengine/env.go:154-156`) now errors. `accountLaunch` already returns that error on the same launch path, so no caller or test asserts different text. Covered.
2. **`PATTERN-closed-area` and its background (`pattern/PATTERN-closed-area.md`).** The change adds no grant and changes no rule text. Covered.
3. **Declared PATTERN changes.** The directive declares none, so there is nothing to check.
4. **Commit message of 8636a2abd.**
   - It has a `Root-Cause:` trailer naming `recordedHubAccountDirs` returning other hubs' dirs inside an area, which is the defect the diff removes. Covered.
   - It has no `Pattern-Departure:` and no `Loosened-Check:` trailer, and none is needed.
5. **Stencil wording.** The diff touches no stencil, so this doesn't apply.

**Findings:**

1. **LOW · consistency** · `internal/shuttleengine/claudeengine/machineusage.go:103`
   - **Summary:** `knownHubAccountDirs`'s doc still says it returns "the Claude account directory of every hub the machine's hub record names, and the told worktree's own". Inside an area it now returns only the own directory. The file header (`machineusage.go:2-3`, "every hub's per-hub block still counts") overstates the same way.
   - **Evidence:** `machineusage.go:103-104` and `machineusage.go:1-3`, against the new early return at `machineusage.go:122-125`.
   - **Fix:** add an "inside an area, only the told worktree's own" clause to the `knownHubAccountDirs` doc, and qualify "every hub's" in the header the same way.

**Tool calls:**
- grep for "per-hub", `recordedHubAccountDirs` and `knownHubAccountDirs` across Go and markdown files, plus `sed` of `doc.go:85-100`: the manifest didn't list the docs and comments elsewhere that describe per-hub usage reads.

I created no throwaway repositories.
