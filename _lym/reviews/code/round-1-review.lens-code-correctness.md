```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on concrete inputs.

**Per function or branch: the case I ran, and the verdict**

- `gatecore.NarrowableTiers`
  - A call with no `--gate`, a `--no-carry` call, and a scoper with neither `narrowsAllForm` nor `diffShare`: all return nil. Correct.
  - An empty kept list returns nil. Correct.
  - A tier with `HoldsTargets` false, or `RunsWhole` false, is dropped. Correct.
- `gatecore.DiffOnlyTiers`
  - High risk with tier1 `diff_only`: returns nil and a line naming tier1. Correct.
  - High risk with no `diff_only` tier: returns nil and no line. Correct.
  - Low risk with tier0 not `diff_only` and tier1 `diff_only`: returns [0 1] and a line naming tier0. Correct.
  - Low risk where every tier is `diff_only`: returns that set and no line. Correct.
  - No ranking: returns the `diff_only` set. Correct.
  - High and low together cannot occur, since `RiskOf` returns one level.
- `narrowDiffOnlyTiers` (changed head)
  - `diffOnlyRisk` runs before the parent check. When the merge base cannot be read, risk stays unranked, the second `parentMergeBase` fails as well and `DiffOnlyParentLine` prints. Correct.
  - A low-risk ranking implies the parent base was read, so `DiffOnlyParentLine` never names a non-`diff_only` tier as one that "sets diff_only". This holds unless the parent read fails between the two calls. Correct.
  - Under go, a low-risk change gives tier0 and tier1 the one `DiffOnlyShare` share and plans the guard step. Correct.
  - Under dotnet, python and typescript, the call goes to `narrowTiersByDir`. Correct.
- `narrowTiersByDir`
  - Every group falls back: the clone is dropped and `sc` comes back whole. Correct.
  - One group falls back and another narrows: the fallen-back tiers keep a whole share and the scope takes form `base`. Correct.
  - A `diffShare` error returns the wrapped error and a way forward; the zero share is ignored. Correct.
  - An empty or inert-only change: `DeriveDiff` returns `Scope{}`, so `dotnetShare` (and `importShare` likewise) gives a share that is neither whole nor `noTests` and holds no modules. `narrowed` becomes true and the tier runs nothing. This matches what the computed scope does for the same derivation. Correct.
  - `sc.whole` stays true beside `sc.tiers`. Its only readers go through `forTier` (`tiers.go:330`, `scope.go:291`), so this is consistent. Correct.
  - A `noTests` share without `shared_build` makes `narrowed` true, so the form is `base`, yet the tier runs whole (`tiers.go:178`). The computed scope behaves the same way. Correct as designed.
- `diffOnlyRisk`
  - No patterns: unranked, with no diff read. Correct.
  - An empty change: `RiskOf` returns none. Correct.
  - A read failure: unranked, logged at Warn. The `diff_only` tiers then still narrow, as they did before the change. Correct.
  - Its base is the same `parentMergeBase` the narrowing uses. Correct.
- `dotnetDiffShare` and `importDiffShare`: pure extractions with the same results and the same error passing. Correct.
- `FlagDiffOnlyNarrowing`
  - An empty file: `document.Kind` is not `DocumentNode`, so it returns unchanged. Correct.
  - `low_paths: []` is not flagged. Correct.
  - No scoper key: no tier is flagged. The template default is `none`, under which nothing moves. Correct.
  - Scoper `go` or an unknown scoper: no tier is flagged. Correct.
  - `diff_only: "yes"` fails to decode and is skipped. Load refuses it too. Correct.
  - `low_paths` set under the `none` scoper: **flagged, but nothing moves** (finding 1).
  - `high_paths` set with no `diff_only` tier, or under `none`: **flagged, but nothing moves** (finding 2).
  - The way forward `lym config gate --unset tiers.tier1.diff_only` goes to `configengine.Unset`, which calls `yamlengine.RemoveKeys` with the dotted key. It looks workable; I did not run it.

**Findings**

1. LOW, design, `internal/gateslot/reinterpret.go:253-258`: `FlagDiffOnlyNarrowing` flags `gate.risk.low_paths` on every hub, including one under the `none` scoper.
   - The flag line claims that a scope-`all` key such as `finalize` now runs every tier over the diff for a change inside those paths.
   - Under `none`, `scoperNarrows` is false (`narrowDiffOnlyTiers`, `scope.go:667`), so `NarrowableTiers` returns nil and nothing moves.
   - The line tells that hub about a change it does not get. The check should read the scoper first, as the `diff_only` loop already does.
2. LOW, design, `internal/gateslot/reinterpret.go:259-264`: `gate.risk.high_paths` is flagged on any hub.
   - The flag line says it "now also runs a tier that sets diff_only whole".
   - On a hub whose tiers set no `diff_only`, or one under the `none` scoper, the high-risk branch of `DiffOnlyTiers` moves nothing (`gatecore/scope.go:345-349`).
   - The behaviour changed only where a `diff_only` tier exists under a narrowing scoper.

I found no other correctness defect in the functions the diff changes.

**Tool calls**
- One grep for readers of `sc.whole` in gatecli, and for nested-key support in `configengine.Unset`. My context did not show either: whether `sc.whole` left true beside `sc.tiers` is read anywhere but `forTier`, or whether the flag line's `--unset` way forward reaches a key inside a tier.

I created no throwaway repositories.
