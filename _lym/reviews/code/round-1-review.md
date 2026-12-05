---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: internal/gatecli/doc.go:243
    summary: The package doc still says every listed planning refusal, a hub with no tier0 among them, closes with the orch role clause, but noTier0Refusal now sends a non-prime session to its parent instead.
    fix: "In internal/gatecli/doc.go, reword the sentence at line 243 to read \"Every such refusal but the `tier0` one closes with a clause for a session that is not the prime:\", leaving line 244 and the four lines the diff added after it as they are."
    origin: lens:code-affected-set
  - id: F2
    severity: LOW
    class: design
    location: internal/loomcli/preflightgate.go#preflightGate
    summary: preflightGate fixes its config dirs at wire time, while the drift closure and hardenPreflight evaluate fabricengine.ConfigDirs at check time; a Bolt checkout unstatable at wire time leaves Board empty, so LoadConfig reports ErrConfigAbsent and the check passes silently.
    fix: "Change preflightGate to take location *lymcwd.Location instead of dirs configengine.Dirs, and call fabricengine.ConfigDirs(location) inside the returned closure before gateslot.LoadConfig; update its doc comment to say it reads the hub's config dirs at each call, and swap the configengine import for fabricengine and lymcwd. In internal/loomcli/wiring.go change the Env field to `PreflightGate: preflightGate(location),`, which keeps the line count at the 1706 cap in cmd/lym/filelength_test.go. Both fabricengine and lymcwd are already imported by package loomcli (wiring.go, hardenwiring.go)."
    origin: lens:code-correctness
  - id: F3
    severity: NIT
    class: consistency
    location: _lym/landing/summary.md
    summary: The change description says the check runs for every loom recipe because every recipe holds agent rows that run lym gate test, which does not hold for the pawl recipe, whose rows include no agent row.
    fix: "In _lym/landing/summary.md, Design decisions, replace the reason of the bullet that opens \"The check runs for every loom recipe\" with: because every recipe either holds agent rows whose instructions run `lym gate test` or a gate row whose `Config.Gate` lookup meets the same refusal."
    origin: lens:code-affected-set
---

The diff makes the change the amended entry asks for.
Preflight refuses only a hub that declares tiers but no `gate.tiers.tier0`, naming the set command.
A zero-tier hub and an absent `gate.yaml` pass, and no fixture of a zero-tier hub changed.
The `lym gate test` refusal names the key, the set command, and the non-prime route to the parent, and it forbids running tests another way.
`RequireTier0` checks the key `planTierRuns` checks, and `Config.Gate` keeps its zero-tier and undeclared-tier behaviour.
The `wiring.go` drift-closure rewrite is forced by the 1706-line cap, not unrequested scope.

### [LOW] gatecli package doc's role-clause sentence still covers the tier0 refusal

**Location:** `internal/gatecli/doc.go:243`
**Issue:** The sentence "Every such refusal closes with a clause for a session that is not the prime: it takes none of the steps, reports status: FAILED and leaves them to the orch" governs a list that includes a hub with no `tier0`.
`noTier0Refusal` (`internal/gatecli/tiers.go:368-374`) no longer appends `roleClause`; it sends the session to its parent.
The four lines the diff adds right after it describe the new route, so the paragraph now contradicts itself.

### [LOW] Gate Preflight check fixes its config dirs at wire time

**Location:** `internal/loomcli/preflightgate.go#preflightGate`
**Issue:** `wiring.go:969` passes `fabricengine.ConfigDirs(location)`, which is evaluated when `wire` runs.
The same diff moves the drift closure (`wiring.go:880`) to evaluate `ConfigDirs` when the check runs, and `hardenPreflight` (`hardenwiring.go:327-333`) also evaluates it at each call.
`ConfigDirs` (`fabricengine/junctionnames.go:57-66`) returns an empty `Board` when the Bolt checkout is not statable.
`LoadConfig` (`gateslot/config.go:312-320`) then reports `ErrConfigAbsent` for the worktree's own file, and `preflightGate` passes it, so a hub without tier0 escapes the check.
The window is narrow, but the inconsistency inside one diff is avoidable at no line cost.

### [NIT] Change description's reason for running the check in every recipe

**Location:** `_lym/landing/summary.md`
**Issue:** The Design decisions bullet says every recipe holds agent rows whose instructions run `lym gate test`.
That is not true of the pawl recipe, whose rows are Preflight, Record-Write, Beam-Up, Beam-Await, Finalize and Beam-Down.
The check is still correct there, since pawl's Finalize gate meets the same refusal through `Config.Gate` (`internal/gateslot/tiers.go:471-472`).

## Rejected

- code-tests, LOW, no row in `internal/shedrecipe/entries_simple_test.go` pins that `preflightEntry` passes `env.PreflightGate` on: a dropped forward wastes a run's tokens but lands no wrong code, loses no data and corrupts no record, so under the rubric's test-economy rule a missing test for this single case is no finding.
- code-affected-set, LOW, `contracts/stencils/burler/burler-template-fixer.md:45-49` gives a burler fixer a no-gate route that differs from the reworded refusal: the stencil is outside the diff, the amended entry asks only for the `lym gate test` refusal's wording, and the old role clause already told the session to report status FAILED, so the diff adds no new conflict.
- handler: the `MeasureCall` and `TierList` rows of `TestConfig_TierUse` now match a shorter substring of the tier0 refusal. Not a loosened check: the new `RequireTier0` row pins the exact text, and `Config.Gate` returns that error unchanged.
