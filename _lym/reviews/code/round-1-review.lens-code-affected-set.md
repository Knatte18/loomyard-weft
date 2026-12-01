```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines they touch.

**Per change, the set found and whether it is covered:**
- **`newScheduler(slots, rootGauge, now)` signature:** called from `serve.go:255`, `scheduler_test.go` (three sites) and `runsession_integration_linux_test.go:58`. All updated. Covered.
- **`openRAMRoot(dir, size, boundMB)` signature:** its one caller is `serve.go:309`, which is updated. Covered.
- **Removed `moduleDownloadDirName`:** nothing else used it, and `runSettings` now uses `farmwire.ModuleDownloadDir`. Covered.
- **`ProtocolVersion` going from 3 to 4:**
  - `relay_test.go`, `socket_test.go` and `state_test.go` are updated.
  - No other Go or md file names "protocol 3".
  - Covered.
- **New JSON fields:**
  - The fields are `modules`, `missing_modules` and `module_bytes`.
  - `pairing_test.go`'s field pin is updated.
  - `farmroute_integration_linux_test.go` moves to `reflect.DeepEqual`, which the slice field forces.
  - Covered.
- **`QueueReport.Hold` now written by the scheduler:**
  - The field's doc at `runmessages.go:146` already says "trim or update".
  - Its readers are `gateslot/chooser.go:181` (`holdUntilLastEnd`, already present), the gate status in `gatecli/farm.go:343` (added) and `farmlisten/state.go:54` (passes the whole report through).
  - The `gatecli/doc.go` status keys are updated.
  - No stencil or spec lists the status keys.
  - Covered.
- **Busy refusal wording, now "… MB free after a trim …":** no parser reads that text. `scheduler_test` and the tier1 busy test assert the new text. Covered.
- **The `farmserve/doc.go` text about caches that "only grow":** removed and replaced. No other doc repeats it. Covered.
- **New `farmTree.Modules` method:** the implementer `worktreeTree` is updated. Whether every fake compiles is the build gate's to decide. Covered.
- **The `-test-bound` flag:** documented in the `cmd/lymfarm/main.go` header. `farmkit` passes only `-test-root` and `-test-slots`. The new tests pass `-test-bound` through their own `connectWithFlags` helper. Covered.
- **Rule documents:**
  - PATTERN-gate-farm already lets modules travel.
  - PATTERN-child-processes: the new `go` spawn in `farmlisten/modules.go` is logged before and after, and waited on through `Output`.
  - PATTERN-sole-parsers lists no go.sum parser, so `WorktreeModules` breaks no sole-parser entry.
  - PATTERN-daemon-wakeups: the diff adds no new loop.
  - PATTERN-lym-files: `stagedModulesName` follows the existing `spoolName` precedent, a farmserve constant under the run's tmp, which lymdirs names.
  - Covered.
- **Declared PATTERN changes:** the directive declares none. Nothing to check.
- **Commit messages and departures:** the range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. The task asks for no bug fix, and the messages agree with the diff. Covered.
- **`docs/overview.md` farm section:** it describes no busy answer, cache growth or module transfer that the diff makes wrong. Covered.

**Findings**

1. **LOW, consistency:** `internal/farmserve/doc.go` (the new paragraph at diff piece 003, lines 70–71) says when a grant names a module as missing, and it says less than the code does.
   - The doc says: "A module needed whole lacks its zip there; any other lacks its go.mod."
   - But `missingModules` (`internal/farmserve/modules.go`, diff 003 lines 118–129) loops over `Module.NeededSuffixes()`. For a module needed whole that is `.mod` and `.zip` (`internal/farmwire/module.go`, diff 005 lines 78–83).
   - So a module needed whole is also missing when its zip is present and its go.mod is absent, a case the doc does not admit.
   - Fix: reword it, for example: "A module needed whole lacks its go.mod or its zip there; any other lacks its go.mod."

No throwaway repositories were created.

Tool calls:
1. A search for callers of `openRAMRoot`, `newScheduler` and `moduleDownloadDirName`, for "protocol 3" pins, for the old busy and "only grow" text, and for packages outside farmserve and farmwire that use `QueueReport` or `LeaseAnswer`. The manifest held the definitions, not the callers.
2. A search for parsers of the busy refusal in gateslot and gatecli, for farmkit's server flags, and for the gate-status test's document struct, plus the farm docs and pattern files. These readers were not in the manifest.
3. A search of PATTERN-sole-parsers, PATTERN-daemon-wakeups and PATTERN-gate-slot for go.sum or farm entries, and for other go.sum readers. This checks whether a sole-parser rule covers go.sum.
4. A read of the farm section of `docs/overview.md` and of the chooser's `Hold` handling. This checks the docs and the reader of the newly written `Hold`.
5. A search for stencils or specs that list the gate status farm keys, and for `farmlisten`'s state passthrough of the queue report. This checks the documentation readers of the new `hold` key.
