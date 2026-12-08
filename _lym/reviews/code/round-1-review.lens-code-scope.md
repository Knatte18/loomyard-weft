```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the board entry's goal points and the goal points back to changes.

**Decisions** (goal points of the board entry under `## Goal`; the record has no `Added after Discussion` entries):

- **G1:** The landing gate scales with the change.
- **G2:** A change with a small impact closure runs, at Finalize, only the tiers and test classes the closure reaches.
- **G3:** A change whose paths the hub marks low risk runs, at Finalize, only the tiers and test classes the closure reaches.
- **G4:** A change touching project files, shared types or high-risk paths still runs every landing tier whole.
- **G5:** A slow tier runs at landing only when the closure reaches one of its test classes.

**Per change, the decision it traces to:**

- **C1, `diff_only` under every narrowing scoper:** traces to G1, G2 and G5. Hunks: `scopekind.go` `diffShare`, `dotnetDiffShare`, `importDiffShare`, `importScopeKind`, `narrowTiersByDir`, `NarrowableTiers`, and the `kind.narrowsAllForm || kind.diffShare != nil` gate.
- **C2, the low-risk move on keys of scope `all`:** traces to G3. Hunks: `DiffOnlyTiers` low case and `diffOnlyRisk`. It reaches every key of scope `all`, not only the landing key (finding 4).
- **C3, the high-risk keep:** traces to G4, in part. Hunk: `DiffOnlyTiers` high case.
- **C4, the flag-only reinterpretation:** forced by C1, C2 and C3, which change what existing config values mean (PATTERN-config-layers, Config reinterpretation). Hunks: `FlagDiffOnlyNarrowing`, `DiffOnlyNarrowingReinterpretationID`, the `configreg` registration and its test, and the new `gatesKey`, `scoperKey` and `tierDiffOnlyLeaf` constants in `gateslot/keynames.go`.
- **C5, prose:** forced by C1–C3, which made it stale. Hunks: `gatecli/doc.go`, `gateslot/doc.go`, `template.yaml`, the `tiers.go` `DiffOnly` comment and the `narrowDiffOnlyTiers` and `scopekind` comments.
- **C6, tests:** forced by C1–C4. Hunks: the `TestDiffOnlyTiers` rows, `TestFlagDiffOnlyNarrowing` and the dotnet step of `TestGateTest_ScopeFlows`.

**Per decision, the changes that build it:**

- **G1:** built by C1–C3, provided the hub opts in with `diff_only` once per tier. The entry does not forbid opting in, and setting `diff_only` once is not the per-run workaround the entry rejects, so this is no finding.
- **G2:** built by C1. With the default config (no `diff_only` set) nothing narrows; I accepted that as opt-in under G1.
- **G3:** built by C2.
- **G4, project files:** built for dotnet by the existing fallback (`internal/dotnetimpact/derive.go:51-52`).
- **G4, shared types:** no change builds it (finding 1).
- **G4, high-risk paths:** C3 builds it for the `diff_only` and low-risk path only. Finalize's `--diff` and `--tier0-base` narrowing still applies to a high-risk change (finding 3).
- **G5:** contradicted where a share selects no test (finding 2).

**Findings:**

1. **BLOCKING, class `scope`, `internal/gatecli/scope.go:657` (`narrowDiffOnlyTiers`).**
   G4 asks that a change to shared types still run every landing tier whole. No change detects a shared type, and the change description says outright that a widely used type selects many classes rather than falling back.
   The class closure misses references that never spell the changed type's name. The diff's own doc edit at `internal/gatecli/doc.go:228` now says a landing gate narrowed by a `diff_only` tier or a low-risk change does not catch those misses.
   Evidence: `_lym/landing/summary.md` (Design decisions, first bullet); `internal/gatecli/doc.go:223-228`.

2. **BLOCKING, class `scope`, `internal/gatecli/scope.go:739-740` (`narrowTiersByDir` → `assignShare`).**
   G5 asks that a slow tier run at landing only when the closure reaches one of its test classes. Two cases contradict it:
   - **No test selected, no `shared_build`:** when the share selects no test, the tier runs whole, at `internal/gatecli/tiers.go:178` and `:334`. A slow tier1 therefore runs whole for exactly the change that reaches none of its classes.
   - **No class of this tier:** when the selected classes are none of the tier's own, the tier's build still runs and discovers no test. The summary's "Bound" bullet admits this.

   Evidence: `internal/gatecli/tiers.go:178-180`, `:332-335`; `internal/gatecli/dotnetscope.go:65-66`; `_lym/landing/summary.md` Design decisions, third and fifth bullets.

3. **MEDIUM, class `scope`, `internal/gatecli/scope.go:751` (`diffOnlyRisk`, consulted only on the `--all` path).**
   G4 says a high-risk change runs every landing tier whole. The risk ranking is read only in `narrowDiffOnlyTiers`, which runs only for the `--all` form.
   Finalize's `--diff` call takes the computed form, and its `--tier0-base` call narrows tier0 under go. Both still narrow a high-risk change, because `changeTrustsNarrowing` never asks `gate.risk`. The summary states "a high-risk change does not switch it off".
   Evidence: `internal/landingshed/finalize.go:1250-1258`, `:1297-1324`; `internal/gatecli/scope.go:120-131`, `:289-297`.

4. **MEDIUM, class `scope`, `internal/gatecore/scope.go:350-352` (`DiffOnlyTiers` low case, via `narrowDiffOnlyTiers`).**
   The low-risk move applies to every `--gate` key of scope `all`: `webster`, `adopt` and `parent-align`, not only the landing key. The entry asks only that the landing gate (Finalize) scale.
   Narrowing `adopt` and `webster` for a low-risk change is unrequested scope. The summary's Design decisions, second bullet, chooses it with no added entry behind it.
   Evidence: `internal/gateslot/template.yaml:27`, `:41-44`; `_lym/landing/summary.md` Design decisions, second bullet.

I made no tool calls and created no throwaway repositories.
