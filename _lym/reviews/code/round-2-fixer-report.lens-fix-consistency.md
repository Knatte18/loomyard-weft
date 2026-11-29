```yaml
lens: fix-consistency
outcome: reported
```

Task: checked that the F1 change agrees with its surroundings.

no findings

- The warning at `internal/hubgeom/beammodes.go:194` now renders its key as the sibling messages in that file do, with `configengine.KeyName` and the module name from `dobbyengine.ConfigSpec()`.
- Its twins hold nothing to change. The other warnings the branch added in `hubgeom` and `configcli` either already render the key in full or name no config key.
- The `readBeamSetting` doc comment still holds, and the search of `internal/hubgeom` tests found no assertion on the `key` attribute.

Tool calls:
- `git diff` of the branch plus a grep of `internal/hubgeom` tests: my context lacked the branch's other added messages and any test assertions on the attribute.
- `grep` of `internal/configcli/configcli.go`: my context lacked the attributes of the re-render warning.
