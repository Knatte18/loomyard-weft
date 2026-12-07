```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fix's change set.

1. **BLOCKING**: `internal/areacli/geometry.go`, `resolvePathGrants` (`Path: target`) as `areaPathOf` consumes it. A config `exec` grant written through a symbolic link now drops the matching directory from the area's `PATH`.
   - Take a hub grant `{kind: path, path: ~/tools, access: [exec]}`, with `~/tools` linking to `/opt/tools`, and a host `PATH` holding `~/tools`.
   - `geom.Grants[].Path` is now `/opt/tools`. `areaPathOf` appends it to `execRows`, and `AreaPath` compares the unresolved `PATH` entry `~/tools` against it with `within`, so neither contains the other and the entry is dropped.
   - Before the fix the row was `~/tools` and the entry was kept. Landlock still permits the exec.
   - If it was the only surviving entry, `PATH` becomes `/dev/null`.
   - No default grant carries `exec`, so only hub-added grants are affected.

2. **LOW**: `internal/areacli/area_test.go`, the `PATH` check now reading `show-environment -g PATH`. The assertion moved but was not red-checked: the red run broke only `configarea.go` and `start.go`. By reading, it should fail if `areaPathOf` returned `""` and the test host's `PATH` holds a directory no execute row covers. I did not run that.

Nothing else found in the other changes:
- **Selvage split line:** outside an area it is unchanged.
- **`isTerminalOrSink`:** `/dev/tty`, `/dev/ptmx` and `/dev/pts/*` behave as intended.
- **`AreaPath` returning `/dev/null`:** both callers handle it.
- **F5 and F11 tests:** both were seen failing with their code broken.

I made no further tool calls and created no throwaway repositories.
