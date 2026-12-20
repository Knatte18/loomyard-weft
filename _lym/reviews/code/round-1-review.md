---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/hubgeom/beammodes_integration_test.go:77
    summary: "TestBeamModes' doc comment, and the change description after it, say each step writes every source it asserts on, but steps 2 to 4 keep sources step 1 set and never rewrite"
    fix: "In internal/hubgeom/beammodes_integration_test.go:77, replace the sentence \"Each step writes every source it asserts on; a failed step ends the flow.\" with \"Each step rewrites the sources its expected values turn on, and the files an earlier step set that it does not rewrite stay in place; a failed step ends the flow.\" In _lym/landing/summary.md, under `## What a reviewer should know`, replace the line \"Each step writes every source it asserts on.\" with \"Each step rewrites the sources its expected values turn on; the files an earlier step set that it does not rewrite stay in place.\" Change no test code: the leftovers can only make a later step fail, never pass. Step 1's farm enable in the gate default layer (beammodes_integration_test.go:140-143) is never reset, and step 4's unread Hub.Farm comes from the machine file's `slots: 0` (:246) either way."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:4
    summary: "The change description says the base held 29 pair adds over 12 copies, but the base test files hold 26 pair adds over 12 copies"
    fix: "In _lym/landing/summary.md:4, change \"29 pair adds over 12 copies\" to \"26 pair adds over 12 copies\". The base deb2c28f's internal/hubgeom/*_test.go hold these AddPair, AddPairWith and Topology.Add calls: autonomy 2, autonomyset 1, beammodes 3, engineworktree 3 (a loop over three slugs), geometry 6, parentof 7 and tasksetting 4 (one call and a loop over three slugs)."
  - id: F3
    severity: NIT
    class: consistency
    origin: handler
    location: internal/hubgeom/geometry_integration_test.go:219
    summary: "The lock-directory step's failure message still calls task-a a freshly added pair, but it is now a template pair whose origin record an earlier step rewrote and restored"
    fix: "In internal/hubgeom/geometry_integration_test.go:219, change the message \"freshly added pair has no lock directory: %v\" to \"the template's pair has no lock directory before the delete: %v\"."
---

### [LOW] TestBeamModes claims each step writes every source it asserts on

**Location:** `internal/hubgeom/beammodes_integration_test.go:77`, and the matching bullet in `_lym/landing/summary.md`.

**Issue:** The steps share one copy, and nothing later resets what step 1 writes:
- the farm enable in the gate default layer (`:140-143`);
- the machine files for desktop and gate slots;
- the Bolt and prime-anchor `beam.yaml`;
- the run-profile file.

Step 2 checks that no failed-read warning is logged (`:229`), and that check reads every one of those files.
Step 4 checks `Hub.Farm` unread on a hub that now has the farm enabled; the old test read it with the farm off.
None of this makes a step pass by accident: step 4's unread farm comes from `slots: 0` (`:246`) either way, and a bad leftover can only make a later step fail.
Only the claim is wrong.

### [LOW] The change description miscounts the base's pair adds

**Location:** `_lym/landing/summary.md:4`

**Issue:** The base test files of `internal/hubgeom` hold 26 pair adds (`AddPair`, `AddPairWith` and `Topology.Add`) over 12 hub copies, not 29.
The copy count is right.

### [NIT] A stale failure message in the lock-directory step

**Location:** `internal/hubgeom/geometry_integration_test.go:219`

**Issue:** The step now runs on `templatePrimeTaskA`.
That pair comes from the template, and the reed and webster step rewrote its origin record and then restored it.
The `Fatalf` text "freshly added pair" describes the old fixture, which added a pair in the step.

## Notes on the focus directive

- Rules kept: the deleted and merged tests and steps keep every assertion, now on fixtures with the property each rule needs:
  - the prime fork for `task-a` and `task-b`;
  - the beam fork for the beam's task pairs;
  - the beam mark for the marked beam;
  - no mark for the board-flag beam `task-b`.
  The beam that `TestBeamModes`, `TestAutonomy`, `TestParentOf` and `TestTaskSettingChain` use now also carries the origin beam mark.
  No assertion in those tests depends on the mark's absence: `BeamModes`, `TaskSettingChain` and `ParentOf` read the board or the parent fields, never the mark.
  The pairs are now pushed, and no changed test asserts an unpushed state.
- Slug reuse in `TestParentOf`: `otherName` is `beam`, so its rewrite replaces the record of `fromBeam`'s parent.
  `ParentOf` reads only the named slug's record (`parentof.go:76-101`), and the board lists no `beam` entry, so `DriverOf` does not walk past it.
  Each row still separates its rule from a passing accident. Not a defect.
- State between folded steps: `TestGeometryOverRealHub` restores `task-a`'s origin record in a cleanup before the lock-directory step reads it.
  Its recreated-sibling step rebuilds `task-b`'s records worktree, which drops the record the button step broke, since `WriteOrigin` never commits.
  `TestTaskSettingChain`'s error steps run only after the `Chains` group's parallel cases have finished.
  `TestBeamModes` is F1.
- Failure handling and isolation: every folded flow returns on a failed step.
  The parallel subtests only read the shared copy, apart from the prime-anchor local file write that the code at the base already made.
  `TestBeamModes` names the process-global state that keeps it serial.
- Template registration:
  - Every pair is used.
  - The build pushes each pair and never the board, and it installs no seam.
  - `TestSetAutonomy` now takes its copy before `boardkit.InstallReplay`, as `PATTERN-test-isolation` asks.
- Measure: the change description's 541/540 before and 285/284 after match `lym gate report`'s tier-2 `package_costs` for `internal/hubgeom`.
  Its 34 to 30 top-level tests match the `func Test` counts at the base and at HEAD.
  The claims about what each test now does match the diff, apart from F1 and F2.
