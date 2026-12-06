```yaml
lens: fix-consistency
outcome: reported
```

Task: check the change set for agreement with its surroundings (twins and cross-references left stale).

**Findings**

1. **LOW**: `internal/farmwire/dependency.go`, the `Dependency` struct (lines 31–40, unchanged by the fix).
   - Its `Version` field has no comment, and the struct doc still reads as if `Version` were the package's version alone.
   - For a Python dependency, `Version` is now `<version>/<cpXY>`. That form is documented only on `WheelVersion`, `WheelHeldFile` and `farmwire/doc.go`.
   - A reader of the struct, or of `farmlisten`'s `worktreeDependencies`, sees `Version` with no hint that Python's carries the tag. The hub and the farm both rely on that form, and the farm's `missingDependencies` ignores the tag unless `WheelHeldFile` parses it.
   - The doc.go sentence "A Python dependency's Version is the package's version and that CPython's tag, as WheelVersion forms it" covers the contract, but at package scope rather than on the field.
   - Fix: add a one-line field comment on `Version` that points to the Python form.

2. **LOW**: `docs/gate-farm.md:196–198`. It says nothing about a wheel being sent per CPython, while `farmlisten/doc.go` and `farmserve/doc.go` now say so.
   - A Python hub whose farm rebuilds for another CPython gets the wheels sent again. The doc says "sends the wheels of the registry packages ... the install reaches on the farm", which stays true.
   - This is a reader-visible gap only. `docs/python-hub.md` was updated for F3 but not for the per-CPython marker. Optional.

**Checked, consistent**
- `pattern/PATTERN-sole-parsers.md:23` names `heldWheelsItem` as the marker's reader and `holdWheels` as its one writer. `markUsed` only changes the marker's modification time and never parses its content, and `isWheelHeldMarker` still parses the path from `farmwire` alone, so the entry still holds.
- All other users of the old `held/<name>/<version>` path, and of the old `Version` form, were updated in tests and docs:
  - the `TestHeldFiles` and `TestIsDependencyFile` rows
  - the `language_test` and `trim_test` fixtures
  - `uvlock_test`'s `Archive` call
  - the archive error text "names no package %s as %s"
- `farmserve/doc.go` has the grant-touch sentence under trim, and the "Bound" sentence ("Neither Go nor NuGet marks a later use") stays true because `markUsed` is Python-only.
- `farmdoc.go` now agrees with `gate-farm.md` on the local causes. Its new anchor-drain line matches `listenerDrainCause`'s message in `farm.go`.

**Throwaway repositories created:** none.

**Tool calls**
1. A grep over `*.md`, `*.go` and `*.yaml` for marker, held and wheel-root mentions. My context did not show twins outside the changed files.
2. A grep of `PATTERN-sole-parsers.md`, `gate-farm.md` and `lease.go` for held, marker, wheel and `Version`. I needed the pattern entry that names the marker readers and writer.
3. A read of `docs/gate-farm.md` lines 194–207, to check whether the Python farm description needs the per-CPython wording.
