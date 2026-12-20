```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. What the diff's changes force outside the lines it touches.

**Affected sets**

| Change | Set checked | Covered? |
|---|---|---|
| New `gatecore` share rules (`tiershare.go`) | `gatecore/doc.go`, `PATTERN-leaf-packages`, `gatecli/doc.go` per card 2 | Yes. "Scope shares" already covers the new rules, and the imports stay standard library only. |
| `shareUnderTierFilter` now also empties a share that selects no test | Its callers (only `narrowTiersByDir`), the `noTests` readers in `tiers.go`, `scope.go` and `importscope.go`, direct tests (none found) | Yes. |
| Helpers moved into `rig_test.go` and the Linux rig file | Headers of files that lost or gained them, build constraints, tier lint and purity (support file), `holdHeavyTree` nesting for the moved subtests | Yes. |
| Removed test, helper and file names | Comments, `pattern/`, `PATTERN.md`, contracts, docs, `cmd/` guard lists, `//testtiming:keep` reasons | Yes. No leftover reference found (research and benchmark reports are exempt under D8). |
| Merged `TestPeerLinkFlows` | `//lym:only finalize`, the file header, skip gating | Yes. |
| Steps folded into `TestGateTest_LiveFlowsOverOneHub` and `FrontLifeCycle` | Their doc comments and file headers | Yes. |
| New `TestCompute`, `TestReportReads`, `TestArchivedRecords`, `TestPlacement`, `TestListener`, `TestReadResultFiles` | File headers, doc comments | Yes. |
| Scripted shortage row removed from `fallbackCases` | The row struct and the assertion that reads it | No, see finding 1. |
| PATTERN changes and `Pattern-Departure:` trailers | None declared, none present | Nothing to check. |

**Findings**

1. **LOW, class `consistency`**: `internal/gatecli/farmroute_integration_linux_test.go:146`
   - The shortage row removed from `fallbackCases` was the only row that set `fallbackCase.wantShortage`.
   - The field is now never assigned, so the comparison at line 524 and its message at line 525 can only ever expect `""`.
   - Fix: drop the field and compare `end.shortage != ""`.
   - Evidence: a case-insensitive grep for `shortage` in that file shows only lines 146 and 524–526, and the removed row is in diff piece 004.

Outside my lens: several commits remove assertions or rows with no `Loosened-Check:` trailer, among them 3, 6, 7 and 14. This is for whoever owns that rubric bullet.

**Tool calls**
1. Printed the test file headers: the manifest held only diff hunks, not the unchanged headers.
2. Grepped the doc comments of changed tests and direct callers of `shareUnderTierFilter` and `narrowTiersByDir` in tests: unchanged comments and test files were not in context.
3. Grepped `shortage` and read `holdHeavyTree`: the `fallbackCase` struct and the helper the moved subtests depend on were not in context.

I created no throwaway repository.
