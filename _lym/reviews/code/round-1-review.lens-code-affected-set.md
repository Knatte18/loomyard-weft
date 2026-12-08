```yaml
lens: code-affected-set
outcome: reported
```

**Affected-set list for each change**

- `gatecore.DiffOnlyTiers` signature change and the new `NarrowableTiers`: the only caller is `narrowDiffOnlyTiers` (`internal/gatecli/scope.go:667-671`), and `TestDiffOnlyTiers` (`internal/gatecore/scope_test.go`) was updated. Covered.
- `scopeKind.diffShare`, `dotnetDiffShare` and `importDiffShare`: the readers are `narrowDiffOnlyTiers`, `importScope` and `dotnetScope`, and all were updated. Covered.
- Behaviour change, `diff_only` under every scoper but `none`: `gatecli/doc.go:44-52` and `:228`, `gateslot/doc.go:166`, `tiers.go:74`, `template.yaml:18` and the `narrowDiffOnlyTiers` doc were all updated. `scopekind.go:34-36` (`narrowsAllForm`) is still true for go. `pattern/PATTERN-test-speed.md:16,76` describe this Go hub's tier4 and are still right. Covered.
- Behaviour change, `gate.risk.low_paths` and `high_paths` now move a key of scope `all`: `template.yaml:68`, `gatecli/doc.go:52` and the `narrowDiffOnlyTiers` doc were updated. Not covered:
  - `template.yaml:27` still describes finalize and adopt as "scope all, the whole tree, or no tier once gate.inert_paths is set".
  - The `cli.go:91` help still reads "all runs every tier whole bar --diff, --tier0-base and gate.tiers.&lt;tier&gt;.diff_only".
  - The `computeScope` doc at `scope.go:235` still says the `--all` form "takes narrowDiffOnlyTiers's narrowing of the tiers that set gate.tiers.&lt;tier&gt;.diff_only".
  - The `loomcli` and `runprofile` risk prose (`loomcli/doc.go:387`, `runprofile/doc.go:21`) is about profiles only and needs no change.
- New reinterpretation `DiffOnlyNarrowingReinterpretationID`: it is registered at `configreg.go:173`, and `configreg_test.go:63` asserts the order. Covered. The way-forward `lym config gate --unset tiers.tier1.diff_only` goes through `configengine.Unset`, then `yamlengine.RemoveKeys` with a dotted key, which is plausible. The config-layers rule (flag with a way forward) is met.
- New gateslot constants `tierDiffOnlyLeaf`, `gatesKey` and `scoperKey`: these duplicate the same constants in `internal/gatecli/keynames.go:19,20,28`. In gateslot itself, the existing literals `"gates"` (`reinterpret.go:41,113`, `config.go:762`) and `keyName("scoper")` (`config.go:468`) are left beside the new constants. Not covered.
- Commit messages: neither commit carries a trailer and none is needed. This directive declares no PATTERN changes, so nothing is due under that rule.

**Findings**

1. **BLOCKING, consistency**, `internal/gateslot/keynames.go:16-23`. The diff declares `tierDiffOnlyLeaf = "diff_only"`, `gatesKey = "gates"` and `scoperKey = "scoper"` again, though `internal/gatecli/keynames.go:19,20,28` already declares each of them. `gatecli` imports `gateslot`, so gateslot should export one constant and gatecli should reference it. gateslot also leaves its own `"gates"` and `"scoper"` literals (`reinterpret.go:41,113`, `config.go:468,762`) beside the new constants. This breaks PATTERN-code-conventions, "Named constants": one named constant, declared once and referenced everywhere. Evidence: `internal/gatecli/keynames.go:19-28`, `internal/gateslot/keynames.go:16-23`, the grep results for `"gates"` and `"scoper"` in gateslot.
2. **LOW, consistency**, `internal/gateslot/template.yaml:27`. The key catalogue still says finalize and adopt run "scope all, the whole tree, or no tier once gate.inert_paths is set". It names only the `--diff` and `--tier0-base` narrowing, although a low-risk change and a `diff_only` tier now narrow these keys under every scoper but `none`. Evidence: `template.yaml:27` read in context.
3. **LOW, consistency**, `internal/gatecli/cli.go:91`. The `lym gate test` help says "all runs every tier whole bar --diff, --tier0-base and gate.tiers.&lt;tier&gt;.diff_only" and leaves out the new `gate.risk.low_paths` move, which narrows every tier of a key of scope `all`. Evidence: `cli.go:91`.
4. **LOW, consistency**, `internal/gatecli/scope.go:235`. The `computeScope` doc says the `--all` form takes the narrowing "of the tiers that set gate.tiers.&lt;tier&gt;.diff_only". That narrowing now also takes every narrowable tier on a low-risk change and none on a high-risk one. Evidence: `scope.go:235` against `scope.go:648-649`.

**Tool calls**
- grep across the repository for files naming `diff_only`, `low_paths`, `high_paths` and the reinterpretation names: the manifest did not cover `docs/`, `pattern/` or other packages.
- Read `PATTERN-test-speed` lines, `gatecli/doc.go:215-230`, the risk prose in loomcli and runprofile, and the head of `configengine.Unset`: to check what is still stale and whether the way-forward verb can reach a key inside a tier.
- Read `configengine/set.go:150-215` and grepped the tests for unsetting a key inside a tier: to confirm `Unset` passes dotted keys to `yamlengine.RemoveKeys`.

I created no throwaway repositories.
