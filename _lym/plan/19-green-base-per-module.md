# Card 19 — green-base-per-module

**Create:**
- `plan:internal/gatecli#greenRun.allTargetsOf` -> `func (g *greenRun) allTargetsOf(tier gateslot.Tier, key string) ([]string, bool)`
- `plan:internal/gatecli#greenRun.wholeBase` -> `func (g *greenRun) wholeBase(tier gateslot.Tier, heldTests []string, isAncestor func(commit, of string) bool) (greenEntry, bool)`
- `plan:internal/gatecli#TestGreenRun_WholeBase` -> `func TestGreenRun_WholeBase(t *testing.T)`

**Edit:**
- `internal/gatecli#greenRun`
- `internal/gatecli#greenRun.recordPass`
- `internal/gatecli#greenRun.carriesOverInert`
- `internal/gatecli#greenRun.coversAllTargets` -> `func (g *greenRun) coversAllTargets(ctx context.Context, tier gateslot.Tier, key string, packages []string, env []string) bool`
- `internal/gatecli#diffBaseGroups`
- `internal/gatecli#runTest`
- `internal/gatecli#scopesHub.greenCarrySteps`
- `internal/gatecli/doc.go`
- `internal/gatecore#InertCarryFacts`
- `internal/gatecore#CarriesOverInert`
- `internal/gatecore#EntryFacts`
- `internal/gatecore#EntryForPass`

**Uses:**
- `internal/gatecore/doc.go`

**After:**
- `18-gate-runs-nested-modules`

**Intent:** Keep a whole pass of the root module alone from becoming the diff base of a tier that now covers two modules.

Today a computed scope diffs from the newest ancestor whose whole entry names the tier's own module.
A call such as `lym gate test ./...` records that entry without running a nested module.
A break in `lymnet` committed before it would then lie below the base and never run.

`greenRun` gains the nested module directories per tier `dir`, set in `runTest` before the scope is computed.
`allTargetsOf` returns the targets a whole run of a tier makes in a module, and whether the module is one the tier covers:
the tier's `all_targets` in its own module, and `nestedAllTargets` in each nested one.
`recordPass`, `carriesOverInert` and `coversAllTargets` use it in place of the comparison with the tier's own module,
so a nested module's whole pass is recorded whole and can be carried over inert history like the root's.
In `internal/gatecore` only comments change: `InTierModule` and `RanAllTargets`, and the two functions that read them,
speak of a module the tier covers and of the targets a whole run makes there, not of the tier's own module alone.
`wholeBase` returns the newest whole ancestor of the tier's own module whose commit also holds a whole entry,
under the same fingerprint, empty args and held tests, for every nested module the tier covers.
`diffBaseGroups` takes the base from it and falls back to the merge base as now.
A commit recorded before its tree had a nested module is then no base, which costs one wider run.

Tests:

- `TestGreenRun_WholeBase`, `tier0`, pins the critical rule, since a wrong base lands unrun code.
  Its rows: no nested module; the root whole alone gives none; both modules whole at one commit give it;
  the nested module whole at an older commit only gives that older commit when the root is whole there too;
  and a nested entry under another fingerprint gives none.
  It adds under 1 second to one `tier0` run.
- `greenCarrySteps`, `tier1`, gains a step with the replaced nested module, made on the pair so that the recorded commit is not the merge base:
  - The pair commits the replace line and a second package in `nested`, and then a change to `nested/n.go`.
  - A `--base` call from the first of those commits passes the changed package, and an `--all` call then runs only the rest of both modules.
    The nested module's whole entry so comes from carried and run packages together, which `coversAllTargets` must judge in that module.
  - A commit to `lib` follows, and the next computed call's derivation line names the commit of the `--all` call.

**ImpactSummary:** The base and carry rules of a tier with no nested module are unchanged; with one, a root-only whole pass no longer narrows later runs.
