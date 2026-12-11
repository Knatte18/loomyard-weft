```yaml
lens: code-affected-set
outcome: reported
```

**code-affected-set list**

1. **`Pool.Inherited` now requires the holder to be the caller or an ancestor** (`internal/gateslot/pool.go`).
   - Callers: `gatecli/run.go:210`, `redfirstcheckout.go:395`, `detachfront.go:331` (`placeCall`) and `driftengine/steprun.go:319`. Each holder is the gate, runner, drift or farmserve process that called `Acquire`, and its slot env reaches only that process's children, so the callers are covered. Farmserve is no exception: its pool and its children share one PID namespace (`farmserve/runner.go:137`, `launch_linux.go:19`).
   - Docs: `gatecli/doc.go` Inheritance and `gateslot/doc.go:66` are updated. `driftengine/doc.go:45`, `cardverify/doc.go:21` and the `farmcore/placement.go:28,65` comments still hold.
   - Stale (F2, F3): `driftengine/steprun.go:310` and `gatecore/detach.go:77`.
   - Tests: `test_integration_test.go:1290` was rewritten and `pool_test.go` `TestInherited` extended. `driftengine/capture_test.go:232` (same process) is covered by the `os.Getpid()` branch. `loomcli/hardenwiring_test.go` is unaffected.
2. **`Holders` parse moved into `readHolder`**: same errors and same skip of a missing record. Covered.
3. **`killTreePlatform` exact leader start** (`internal/proc/tied_linux.go`).
   - Other `KillTree` callers: `pairteardown/loop.go:40`, `shedverbs/loopenvelope.go:267`, `gaterun/child.go:84,141` and `gatecli/detachfront.go:672`. Every `TreeRecord` with a group (`tied_linux.go:33`, `verifyrun/run.go:108`, `gaterun/child.go:84`) records PGID equal to the PID and that pid's own start time, so the new check matches them. `killLeftovers` runs after the leader ended, so the member scan applies there. Covered.
   - Docs: `proc/tied.go:86-90` is updated. `runproc/doc.go:40` describes runproc's own group check, not `KillTree`, so it is not affected.
4. **`line.json` removed when the line ends** (`cardverify.go`).
   - Reader: `endStrayLine` at `detachfront.go:667`, plus `gatecore.EndsStrayLine` and its doc at `detach.go:211-219`. These are consistent, and the `gatecli/doc.go` addition covers the change.
   - Test: `detachfront_integration_test.go:723` is updated.
5. **Process-wide run record stamps** (`runstamp.go`, `run.go`): `WriteRunRecord` has one production caller, `run.go:868`, so every record writer shares the sequence. The removed `lastStamp` field comment has no other reference. Covered.
6. **Doc-only changes** (`gatecli/doc.go` slot-hold bound, `runCard` comment): nothing outside the diff depends on them.
7. **The study these faults come from**: `docs/research/bug-hunt-gate.md` (table rows 43-53) and its index entry. Not updated, so it is stale (F1).
8. **Commit messages**: all four match their diffs. No `Pattern-Departure:` trailer, and each bug-fix commit carries a `Root-Cause:` trailer that names the defect its diff removes. Covered.
9. **Declared PATTERN changes**: the directive declares none.

**Findings**

- **F1. BLOCKING, scope.** Location: `docs/research/bug-hunt-gate.md:9` and `docs/research/README.md:63`.
  - The diff fixes five of this study's eleven filed faults: `card-line-kill-reused-pgid`, `gate-slot-inherit-any-holder`, `gate-run-record-name-collision`, `gate-slot-hold-bound-doc` and `card-verify-plan-edit-doc` (bug-hunt-gate.md:43,46,52,53,54).
  - The report's preamble outcome and its index entry still read "open; nothing has yet acted on the study."
  - `PATTERN-research-preamble` says a change that acts on a study updates both in the same change.
  - Evidence: bug-hunt-gate.md:5-10, README.md:62-63, `pattern/PATTERN-research-preamble.md` Rule, last bullet.
  - Fix: in both places, replace the outcome text and keep `status: open`. For example: "open; `card-line-kill-reused-pgid`, `gate-slot-inherit-any-holder`, `gate-run-record-name-collision`, `gate-slot-hold-bound-doc` and `card-verify-plan-edit-doc` are fixed; the other six filed faults are open." Leave the rest of the report unchanged.
- **F2. LOW, consistency.** Location: `internal/driftengine/steprun.go:310` (`acquireSlot` doc).
  - The comment says "A run whose InheritedSlot the pool reports as held takes that slot".
  - The pool now reports a slot as inherited only when the slot's holder record names the run's own process or an ancestor of it.
  - Evidence: steprun.go:310, pool.go `Inherited`.
  - Fix: reword to "A run whose InheritedSlot is held by this process or an ancestor of it, as the pool reports, takes that slot and acquires none."
- **F3. LOW, consistency.** Location: `internal/gatecore/detach.go:77` (`PlacementFacts.InheritedSlot` doc).
  - The comment says "whether the hub's pool holds the slot the call's environment inherited".
  - The fact `placeCall` writes (`detachfront.go:331`) is now also conditioned on the holder being the call's process or an ancestor.
  - Fix: reword to "InheritedSlot is whether the call's environment names a slot of the hub's pool that the call's own process or an ancestor of it holds."

No throwaway repositories created.

Tool calls:
1. Grepped inheritance comments in the neighbouring packages, plus the docs, pattern and research references. The context held only the call sites, not their docs or the research docs.
2. Read the head and slug table of `bug-hunt-gate.md`, its index entry and the diff stat, to check the study preamble against the diff.
3. Read the `PATTERN-research-preamble` background and the filed-faults table, to ground F1 in the rule.
4. Read the README index entry and `gatecore` `EndsStrayLine` docs, and grepped for prose describing the old kill or stamp rule.
5. Read `runproc/doc.go:34-46` and listed the `KillTree` callers outside `proc`, to see whether the leader check affects them.
6. Read the `TreeRecord` constructors and `gaterun/child.go` `KillTree` use, to confirm every record's start time is its leader's.
