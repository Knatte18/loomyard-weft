# Landing gate narrows to the change under any scoper, moved by path risk

A gate key of scope `all`, such as `finalize`, ran every tier whole on a hub under the `dotnet`, `python` or `typescript` scoper, whatever the change touched.
`gate.tiers.<tier>.diff_only` narrowed a tier to its change only under the `go` scoper,
and `gate.risk.low_paths` narrowed only keys of scope `diff`.
A .NET hub whose `finalize` key lists a slow tier1 so paid for the whole tier on every one-file landing.

## What changes

- **`diff_only` under every narrowing scoper.**
  A key of scope `all` now runs a `diff_only` tier over the scoper's share of the diff from the merge base with the parent branch:
  the impacted Go packages, the .NET test projects and their class filter terms, or the Python and TypeScript test files the change reaches.
  The non-Go share is derived once per tier directory through the same per-directory derivation the computed scope uses
  (`scopeKind.diffShare`, filled for the dotnet, python and typescript kinds),
  so a change to a `.csproj`, `.props`, `.sln` or any other file the derivation cannot follow still falls back to whole and names why.
  The `none` scoper still narrows nothing.
- **Path risk moves the narrowing.**
  A change whose every path matches `gate.risk.low_paths` runs every tier of a key of scope `all` that runs whole and takes targets over the diff, as `diff_only` does.
  A change touching a `gate.risk.high_paths` path keeps every `diff_only` tier whole.
  Each move prints one line naming the key, the tiers and the config key behind it.
  The decision lives in `gatecore` as `NarrowableTiers` and `DiffOnlyTiers`, pure functions over the call's facts.
- **Config reinterpretation, flag only.**
  `gate-diff-only-narrows-by-risk-and-scoper` flags, at the next reconcile, a hub that sets `gate.risk.low_paths`, `gate.risk.high_paths`,
  or a `diff_only` tier under a scoper other than `go`, since each now moves a landing it did not move before.
  It rewrites nothing; each line names the way back.

With this, the hub in question sets `gate.tiers.tier1.diff_only: true` (and, if it wants, on tier0),
and a landing runs tier1 only over the test classes its change reaches,
while a change to a project file, or to a path it marks high risk, still runs tier1 whole.

## Design decisions

- A "small closure" is read as a derivation that does not fall back.
  The dotnet derivation already falls back for project and build files, and a widely used type selects many classes rather than falling back.
- The low-risk move applies to every key of scope `all`, not only `finalize`, matching how `diff_only` already applies to every such key.
- A narrowed share that selects no test keeps its existing rule: a tier without `shared_build` runs whole, so a compile break still fails.
- Finalize's own `--diff` and `--tier0-base` narrowing is unchanged; a high-risk change does not switch it off.
- Bound: a narrowed .NET tier receives the selected class terms ANDed with its own `filter`, so its build still runs when none of the selected classes is that tier's; the run then discovers no test.

## Tests

- `TestDiffOnlyTiers` (tier0) gains rows for the high-risk, low-risk and no-move cases, and the line each prints.
- `TestFlagDiffOnlyNarrowing` (tier0) pins which values the reinterpretation flags and that the file is never rewritten.
- A step of `TestGateTest_ScopeFlows` (tier1) runs a `finalize` call under the dotnet scoper three ways:
  a `diff_only` tier1 runs the selected test class while tier0 runs whole,
  a high-risk change runs both whole,
  and a low-risk change runs both over the selected class.

## Merge danger

**Door:** one-way
**Blast radius:** gate
