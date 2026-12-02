```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set searches for F2, F7 and F8 and check the fix covers every member.

**Findings**

1. **MEDIUM** — F7 covered only 4 of the production comments that claim a test use no remaining test makes. Siblings of the fixed `commit.go:49` comment were left:
   - `internal/fabricengine/pendingflags.go:45`: "a test swaps it for a recorder".
   - `internal/fabricengine/cleanup.go:27`: `removeBeforeWeftDeleteHook`, "a test can use it to move origin's branch".
   - `internal/fabricengine/cleanupremotewarp.go:54`: `afterEnumerate`, "a test uses it to move a tip in between".
   - `internal/fabricengine/destroy.go:1699`: `seedPushHook`, "a test sets it to move origin between the two pushes".
   
   Evidence: a grep of `export_test.go` and every `*_test.go` in `internal/fabricengine` for `exitDeferred`, `removeBeforeWeftDeleteHook`, `seedPushHook`, `spawnDetachedPushFn`, `afterEnumerate`, `refill` and `leftoverSeam` returned nothing. Every one of these seams has no remaining test use, which is the same premise as the four comments the fix corrected.
   
   I did not check the other test-use comments the grep listed: `anchormove.go:21`, `add.go:25`, `merge.go:27` (lock-wait hook, still used), `scratchlink.go:31,35`, `remove.go:566`, `revert.go:23` and `destroy.go:747`.

2. **LOW** — F2: `docs/benchmarks/test-redundancy.md:795` still cites `TestCleanup_RefusesWhenPrimaryWeftBranchIsUndeterminable`. The `docs/research/**` and `docs/benchmarks/**` files cite the deleted `TestPushPairAnchored_PushesBothSides...`, `TestCloneSingleRepo_FailedSeedPushLeavesNothing` and similar names. These are dated measurement and survey reports, so I judge them exempt and not stale. `test-redundancy.md` is also a snapshot, so I did not treat it as a finding either. Still, the fix covered `pattern/` completely: the search of `*.md`, `*.go` and `*.yaml` outside `_lym` and `.lym` found no other `pattern/` citation of a deleted name.
   - `internal/fabriccli/requiredseams_integration_test.go:30` defines its own `TestOriginCodeTip_ReadsTheMachineThroughTheInstalledCodec`. It is a different test, not a stale citation.

3. **LOW** — F8: `live-state` still appears in `docs/benchmarks/test-redundancy.md:637` ("the live-state harness copy") and in the `docs/research/speed/**` reports. These are measurement reports and out of the finding's scope. No `.go` file still names it, so `internal/hubforge` is fully covered.

**Unchecked:**
- F1: the class producers, because the fixer's red-check already covers them.
- F3, F4, F5 and F6: not set-premise findings.

**Calls made**
1. grep for the deleted test names across `*.md`, `*.go` and `*.yaml`: to rerun F2's search over the whole repo, since the fixer's context held only `pattern/`.
2. grep for `live-state` in `*.go` and `*.md`: to rerun F8's search beyond `hub.go` and `seed.go`.
3. grep of `fabricengine/*.go` for test-use comment phrasing: to rerun F7's search beyond the four named sites.
4. `ls export_test.go`, grep for `exitDeferred`, and read the `cleanup.go`, `cleanupremotewarp.go` and `destroy.go` comment lines: to confirm the siblings' text and whether `export_test.go` survives.
5. grep for the seam names in `export_test.go` and the test files: to confirm no remaining test uses them. It found none.

No throwaway repositories were created.
