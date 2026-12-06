```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete input, an edge value or a failing call included.

**Functions and branches, the case run, verdict**
- `uvPythonToolchain.callerToolchain`: a `.venv` interpreter that links into a uv install, and a failing `uv python dir`. Correct; the error carries the program and its arguments.
- `uvInstallOf`: a `.venv` link into the install, a system interpreter, and the install directory itself (`rest == ""`). Correct. `relative` is used before `err` is checked, but that does no harm.
- `uvPythonVersion`: `uv 0.13.9` with no build suffix, and empty output. Correct.
- `carriedFiles` and `writeToolchainRoot`: an install that already holds `bin/uv` is skipped by `Lstat`; uv missing from PATH fails before anything is written. Correct.
- `readUVLock`: a missing file, a TOML parse error, and a lock with no `version` key (reads as 0). All refused with a reason. Correct.
- `readLockedPackages`: a toolchain with no version and no `uv.lock` present. Wrong: it errors instead of naming no package (F3).
- `reachedPackages`: no editable or virtual project gives an error. Fork edges that carry a version pick the right one. A git source on a reached package gives an error. A `path` source is skipped. Correct.
- `fittingWheel`, `pythonTagFits`, `platformTagFits`: `cp36-abi3-manylinux…_x86_64` on CPython 3.12, `cp310-abi3` on 3.9 (refused), `py2.py3-none-any`, a build-tag name of 6 fields, `musllinux` (refused), and a `path` wheel with no URL. Correct.
- `evalMarker`, `markerTokens`, the parser and `compare`: `'linux' in sys_platform` (flipped), `not in`, a quoted `"and"`, an unclosed string, `extra != 'x'`, and `python_full_version == '3.14.*'`. Correct.
- `compareVersions` and `versionParts`: `3.13.0rc1 < '3.13'` gives false, where PEP 440 gives true. Wrong (F2).
- `holdWheels` and `fetchWheel`: a cached wheel is not fetched again; a listing change rewrites the marker; a non-200 answer is an error. Correct.
- `writeWhole`: a SHA-256 mismatch leaves no file and removes the temp file; two concurrent writers each use a random temp name and rename it in place. Correct.
- `uvLockDependencies.archive`: an empty `Cache` refuses; a mixed-case name in `missing` matches through normalization; markers go after all wheels. Correct.
- The farm's missing check together with `WheelHeldFile`: a farm holding the marker of `cffi 2.0.0` from a CPython 3.12 run, asked by a CPython 3.13 run. Wrong (F1).
- `heldWheelsItem` and `cacheItems`: a marker that vanishes between listing and read is skipped; a missing listed wheel adds 0 bytes. `removeItem` removes the marker first and ignores `ErrNotExist` on wheels. Correct.
- `State.ToolchainCause`: the provisioned toolchain, a held one, another version, a provisioned entry with no version, and a record with no `provisioned` key. The last is misreported (F4).
- `serveClient` held check: `h.mu` is taken and released around reading `Held`, and no caller holds it at that point (`socket.go:218-224`). A held toolchain is relayed as named. Correct.
- `hold` and `drop`: `Held` is set on each hold and cleared on drop. Correct.
- The `run.go` `Provisioned` field: an unread anchor gives `{python, ""}`. Correct.
- `listenerDrainCause` with the anchor recheck: first read after one minute; the anchor read fails, then succeeds, after a failed initial read. Drains, which is correct, but the message is malformed (F5).
- `worktreeTree.Toolchain`: no state path, an unreadable record, and a cause found (`errors.As` with a value-receiver string type). Correct.
- `worktreeTree.Dependencies`: an extra language gets no version; the own language gets the checked toolchain. Correct.
- `execution.worktreeToolchain` and `dependencyCause`: the `sync.Once` keeps the error for the whole call; a Go hub's cause is `""`. Correct.
- The `farmBar` dependency case runs only after every earlier case. Correct.

**Findings**

F1. BLOCKING, design. Location: `internal/farmwire/dependency.go#WheelHeldFile`, with the farm's check at `internal/farmserve/language.go:214-236`.
A Python package's held marker is keyed by name and version alone. Which wheels fit depends on the CPython minor version and the architecture (`internal/farmlisten/uvlock.go#fittingWheel`).
`missingDependencies` counts a package as held once its marker file exists (`language.go:222-232`). Suppose a farm holds the marker of a compiled package from a CPython 3.12 run. A later run on 3.13 reports that package as held, so its `cp313` wheels are never sent.
That later run might come from the same hub after the anchor's CPython moved and the listener drained, from a held toolchain of another minor, or from another hub on the same RAM root. Its offline `uv pip install` then finds no matching distribution, and the tier fails on the farm instead of falling back.
The receive side cannot repair this either: a file the cache already holds stays (`farmserve/doc.go:203-205`).
Fix: key the marker by target too, such as `held/<name>/<version>/<cpXY>-<machine>`, carried in the Dependency the hub names. Or name a dependency per wheel file, so the farm's missing check covers each fitting wheel.

F2. LOW, design. Location: `internal/farmlisten/pymarker.go:257-276` (`versionParts`, `compareParts`).
Pre-release suffixes are dropped, so a `3.13.0rc1` toolchain compares equal to `3.13`.
`python_full_version < '3.13'` then evaluates false, where PEP 440 says true, so the wrong fork's edges are followed.
The python row's `version_pattern` admits `rc`, `a` and `b` toolchains, so this case is reachable.
Evidence: `internal/langtable/languages.yaml` `version_pattern`, and `versionParts`, which breaks at `rc1`.

F3. LOW, design. Location: `internal/farmlisten/uvlock.go:674-690` (`readLockedPackages`).
It reads `uv.lock` before it checks the toolchain's version. A hub of another language that names python in `gate.farm.toolchains` reads with a version-less toolchain. When that worktree has no `uv.lock`, the read errors instead of naming no package, against its own doc comment.
`farmDependencies` then logs a Warn for the extra language on every farm-bound call (`internal/gatecli/farmchoice.go:257-261`).
Fix: call `toolchain()` first and return nil, nil for an empty version before `readUVLock`. `LocalCause` reads the hub's own language only, so it is unaffected.

F4. LOW, consistency. Location: `internal/farmlisten/state.go#ToolchainCause`.
Take a state record with no `provisioned` key, as written by a listener of a lym build from before this change, until it drains. The cause then says the listener "read no <lang> toolchain in the hub's anchor worktree", and every attempt stays local for a reason that is false.
Fix: when `Provisioned` holds no entry at all, return `""` and leave the toolchain for the farm to judge, as before. Keep the anchor message for an entry of the language with an empty version.

F5. NIT, consistency. Location: `internal/gatecli/farm.go:284`.
When the listener read no toolchain at start, the drain cause renders `not to the "" the listener provisions`.
Fix: when `provisioned.Version == ""`, say the listener provisioned none.

Tool calls:
1. `internal/farmlisten/socket.go:185-250`, to check whether `h.mu` is already held there; the `accept.go` hub construction, to see where `record` is set; `internal/farmserve/language.go` `missingDependencies`, to confirm the farm checks markers only; and the `writeEntry` signature. None of these were in the manifest.

No throwaway repositories created.
