```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I looked at what the diff's changes force outside the lines it touches.

**Affected set per change**

| Change | Set found | Covered |
|---|---|---|
| `PairBranchFacts.CodeHasOrigin` removed | `internal/fabricengine/pairbranch.go` (setter) and `pairbranch_test.go`. No reader, doc or guard names it, and the field's comment is reworded. | yes |
| `ReplayResult.SeedDropped` removed | `replay.go` and `replay_test.go`. Engine readers (`bolt.go:619`, `pull.go:777`) use `Dropped`, which still takes the seeds. | yes |
| Shared helpers moved from `takeover_test.go` to `flowwalk_test.go` | All users are in the same test package: anchorchange, boltpull, discard, handover, mergeflow, parenttips, pull, replay, takeover. Signatures are unchanged and `checkVerdicts` still has users. | yes |
| `walkFlow` replaces six loops | add, cleanup, remotewarp, removal, teardownchild, pairpush. Their doc comments still fit. | yes |
| Test files deleted (answer, clonechecks, namesets) and tests removed or renamed | Names searched in the whole tree. The only hits are dated measurement data under `docs/research/speed`, which record past runs and are not stale. | yes |
| Headers of trimmed test files | All 27 modified files' headers read. Each still describes what its file holds. | yes |
| Tests that pattern backgrounds name | `TestPrimaryWeftBranch`, `TestPlanBoltSquash`, `TestCheckSquashedChain`, `TestBoltSquashRule`, `TestRealignVerdict`: the diff touches none of them. | yes |
| PATTERN entries | None declared. `PATTERN-fabric-core` ("table rows over made-up snapshots") and `docs/overview.md:2891` still hold. | yes |
| `Pattern-Departure:` trailers | None in the range, and none needed that I found. | yes |
| Stencils | None changed. | n/a |
| Change description's "What covers it now" table | Checked against the tests it points to. | one row wrong, finding 1 |
| Change description's paragraph on checks that lost their tables | Checked against the unwire flow. | incomplete, finding 2 |

**Findings**

1. **LOW, consistency, `_lym/landing/summary.md:38`.** The row says the wiring and anchor-change flows over real git now cover `TestJunctionNameSets`. They do not cover its hub-reserved filter.
   - The deleted row `HubReservedNamesFiltered` was the only test that a reserved name in `pathspec` is dropped from both name sets. See `diff/004-internal-fabriccore-part4.diff:221`.
   - The rule is `FilterHubReserved` (`internal/fabriccore/namesets.go`). Its comment says such a name wired as a junction "would collide with the hub path of the same name".
   - A search of the test files under `internal` and `cmd` finds `HubReservedNames` only in `internal/fabriclayout/hubpaths_test.go:100`, which checks the list and not the filter. The wiring flows found use only `_extra` (`broadreconcile_test.go:103`, `pushsyncstatus_integration_test.go:341`).
   - The record's D7 lists name sets under "Goes", so the deletion is licensed and only the claim is wrong.
   - Fix: say in that row that the filter of hub-reserved names is untested.

2. **NIT, consistency, `_lym/landing/summary.md:46`.** The paragraph says the unwire result "lost" its table, but not that nothing asserts it now.
   - The removed `UnwireVerdict` subtest was the only check of `WeftContent` and `GitExclude`. A search for both, and for `weft_content` and `git_exclude`, finds no test that asserts them.
   - The unwire flow at `internal/fabriccli/pushsyncstatus_integration_test.go:264-296` asserts only `applied`, `mutations` and a clean prime.
   - The other table rows do name what is left untested, for example "the text for a code worktree is untested".
   - Fix: add that the unwire report's records-content and exclude fields are untested.

**Seen, not raised**
- `PairBranchFacts.RecordsHasOrigin` (`pairbranch.go:95`) is now set by the engine (`fabricengine/pairbranch.go:194`) and read by nothing. It had no production reader before the diff either, and D9 names only the other field, so removing it would be unrequested scope.
- The `Loosened-Check` line for `TestLiveWorktreeOnBranch` says five rows are gone, but the diff drops six and renames one. A pushed commit message cannot be amended.
- The fully deleted tests have no `Loosened-Check` trailer. They are named only in the change description. I leave that to the handler.

**Tool calls**
1. Header comments of the modified test files: the diff shows only the changed ones.
2. `readPairOtherPrefix` and all uses of `RecordsHasOrigin` and `Dropped`: needed to find readers of the removed fields and their siblings.
3. The unwire CLI flow and the tests that touch code tips or name sets: needed to check the description's coverage claims.
4. Users of the shared helpers, and docs that mention the package's tests: not in the manifest.
5. `codeTipAt`, and tests naming the reserved-name filter or the unwire fields: needed to confirm findings 1 and 2.

I created no throwaway repository.
