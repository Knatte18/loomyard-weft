```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Per change: the set found, and whether it is covered**

1. **New scope value `own` (`gateslot.ScopeOwn`), checked by `decodeGates` and named in its refusal message.**
   - `config_test.go` "an unknown scope" row: covered.
   - `tiers.go` `GateKey.Scope` comment: covered.
   - `gateslot/doc.go:123`: covered.
   - `template.yaml` comment: covered.
   - `lym gate test` long help (`cli.go`): covered.
   - `withGateScope`: covered.
   - `gateKeyRefusal` `--diff` and `--tier0-base`, which take `!= scopeAll`: covered without edit.
   - `run.go:501`, the `--copies` refusal's way forward, still says "name a key of scope diff or all" and leaves out `own`, which also accepts `--copies`. Not covered.
   - `scope.go:340`, the derive error under `own`, still says "cannot derive the impacted set". Not covered.
2. **Template moves `darn-write` and `code-burler-fix` to `own`.**
   - `config_test.go` `templateDefaults`: covered.
   - `loomcli` `landingdeps_verify_test.go:36` and `wiring_darn_test.go:398` string replacers: covered.
   - `loomcli/roundgate_test.go:42` replacer keys on the tiers prefix only: still matches, covered.
   - `PATTERN-test-speed.md` key table: covered.
   - `PATTERN-gate-slot.md:95-115`, `darn-recipe.yaml:108-116, 254-262`, `loom-status-spec.md:172`: these name the keys, not their scope, so they are still correct.
   - Standalone test configs that pin `scope: diff` on these keys still load, since `diff` stays valid: `loomshed/verifygate_integration_test.go:149-150`, `websterengine/verifygate_integration_test.go:51-52`, `websterengine/runlevel_git_test.go:79`, `webstercli/verify_integration_test.go:58`, `configcli_test.go:1110-1114` (an unset, which runs no reinterpretation). Covered.
   - `docs/dotnet-hub.md:131-132` still recommends `darn-write` and `code-burler-fix` at `scope: diff`. Not covered.
3. **`impactset.DeriveChangedTargets` and the `changedOnly` parameter on `targetsFor` and `impactedFor`.**
   - The only callers are `computeScope` and `targets_test.go`, both updated.
   - `tier0BaseScope` keeps `DeriveTargets`, correctly, since it serves scope `all`.
   - `impactset/doc.go` is updated.
   - The file header at `targets.go:1` still says "declares DeriveTargets and its pure core: the impacted packages". It is still accurate as far as it goes, so this is no finding.
   - The `Targets` type doc at `targets.go:17` ("the impacted set of a diff") is now loose under `changedOnly`. NIT, below.
4. **Reinterpretation `gate-writer-keys-scope-own`, registered in `configreg`.**
   - `configreg.go:162` registration: covered.
   - The hub's `_bolt/_lym/config/gate.yaml` (`darn-write` and `code-burler-fix` at `{tiers: [0, 1], scope: diff, reports: []}`) is reached by this rewrite on the next walk: covered.
   - The rule documents that define a Reinterpretation do not fit this use. Finding 1 below.
5. **`cli.go` help: "prints the result once the run ended" became "then prints the result".** Commit 52c75a134 explains it as shortening the help under its cap. No doc or test asserts the old text. Scope belongs to the scope lens.
6. **Commit messages and departures.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers are in the range. No declared PATTERN changes are rendered into the directive, so nothing is owed under "Declared PATTERN changes landed".

**Findings**

1. **MEDIUM, design.** Location: `internal/gateslot/reinterpret.go:87-135`, registered at `internal/configreg/configreg.go:162`.
   - Summary: `MoveWriterKeysToOwnScope` uses the Reinterpretation mechanism outside its documented contract. It moves a hub's explicit `scope: diff` forward to a new value, where a Reinterpretation keeps a hub's old meaning or flags it.
   - Evidence:
     - `configreg.go:105-106`: "It carries the rewrite that keeps the meaning each hub gave the value".
     - `pattern/PATTERN-config-layers.md:160`: "a binary carries a `configreg.Reinterpretation` on its module that rewrites the value to its old meaning, or flags it with a way forward".
     - The meaning of `diff` does not change in this diff.
   - The rule documents now describe the mechanism wrongly, and the range carries no `Pattern-Departure:` trailer.
   - Either the contract text (`configreg` doc, `Reinterpretation` doc and the PATTERN background) is widened to cover a hub's value moved to a new template default, or the hub's file is changed another way.
2. **LOW, consistency.** Location: `docs/dotnet-hub.md:131-132`.
   - Summary: the recommended .NET gate keys still give `darn-write` and `code-burler-fix` `scope: diff`, while the template now gives them `own`.
   - Evidence: `docs/dotnet-hub.md:129-133`; the Goal's "its documented defaults change with it" (`decision-record.md:35`).
   - Behaviour is the same under the dotnet scoper, since `own` is `diff` there (`gatecli/doc.go` added line).
3. **LOW, consistency.** Location: `internal/gatecli/run.go:501`.
   - Summary: the `--copies` refusal's way forward, "name a key of scope diff or all", leaves out `own`, which `gateKeyRefusal` also accepts for `--copies`.
   - Evidence: `run.go:500-501`.
4. **NIT, consistency.** Location: `internal/gatecli/scope.go:340`.
   - Summary: under scope `own` the derive error still says "cannot derive the impacted set of the diff". The set derived there is the changed packages alone.
   - Evidence: `scope.go:316-319, 335-340`.
5. **NIT, consistency.** Location: `internal/impactset/targets.go:17`.
   - Summary: the `Targets` doc, "the impacted set of a diff", no longer describes what `DeriveChangedTargets` returns in the same type.
   - Evidence: `targets.go:17` and `targets.go:61-68`.

**Tool calls**

- Grepped `PATTERN-test-speed`, `PATTERN-gate-slot`, `PATTERN.md` and the specs for scope wording, to find rule documents describing the scope that the manifest had not covered.
- Read `PATTERN-test-speed.md:120-150` and the `gateslot/doc.go` scope lines, to check the guard-step rule text against `own`.
- Grepped the tests for string-replaced or seeded `darn-write` and `code-burler-fix` entries, to find fixtures that assert the template's old scope.
- Read `configcli_test.go:1085-1135`, to see whether the seeded `scope: diff` assertion runs through the reinterpretation walk.
