```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each thing the diff changes, I looked for whatever calls, reads, asserts or documents it, and checked whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered**

1. **New `--placement` flag on `lym area place-window`, now required.**
   - The only caller is `openHostWindow` (`internal/areacli/hostexits.go:66`), which passes the flag. Covered.
   - Its test, `TestHostWindow` (`internal/areacli/hostexits_test.go:74-77`), was updated. Covered.
   - Docs for the verb: the package doc (`internal/areacli/doc.go:55-58`) and the verb's `Long` help (`placewindow.go:58-60`) were updated. Covered.
   - `docs/overview.md:1063` lists the hidden verb by name only. Nothing there goes stale.
   - The reed verb of the same name (`internal/reedcli/placewindowchild.go`, `internal/kwinplace/child.go:22`) is a separate command and is not affected.
2. **`wireHostExits` and `openHostWindow` take a new `placement` argument.**
   - `wireHostExits` has one caller, `inside.go:153`, which was updated. Covered.
   - `openHostWindow` is reached through `export_test.go` (`OpenHostWindow`); both calls in `hostexits_test.go` were updated. Covered.
3. **`hostPlacementRequest` no longer returns an error and no longer reads the desktop template.**
   - Its one caller, `placeHostWindow`, was updated. Covered.
   - The `ModeFrom` log text changes. Its readers are the placement log lines in `kwinplace/flow.go:340,380` and `arm.go:42,91`. Nothing asserts the old text: a grep for "built-in desktop" / "built-in default of desktop" finds no hit. Covered.
4. **New area file key `window_placement`, with `File.WindowPlacement`, `PlacementMode`, the `validate` refusal and `WindowPlacementKey`.**
   - Readers through `LoadFile`: start, stop (falls back to an empty `File`), measure, deploy, attach, show and supervise. Only supervise uses the new key. `show` prints none of the scalar keys (`show.go:63-101`). Nothing is left wrong.
   - The writer, `initialAreaFile` (`init.go:138`), leaves the key out, so a new file defaults to `same`. That is consistent.
   - Docs: the `areaengine` package doc, the `File` field comment and `docs/overview.md:1069` were updated. Covered.
   - Rule documents: `pattern/PATTERN-config-layers.md` says only `internal/areaengine` reads the area file, and that still holds, since the supervisor passes the mode on by flag. `PATTERN-closed-area` also holds: there is no new host exit and the key cannot be changed from inside the area. `PATTERN-code-conventions`: the key name is one named constant, as the existing keys are. Covered.
   - Templates: `internal/desktophook/template.yaml:3` and `internal/dobbyengine/template.yaml:11` describe `desktop.` and `beam.window_placement` and make no claim about area windows. Nothing is left wrong.
   - Fixtures: `reedcli/attachhost_test.go:50` and `cmd/lym/areahubrefusal_integration_test.go:49` write `File{Shortname}` only, so they are unaffected.
5. **The manual-check steps in `docs/overview.md:1072-1077`.**
   - They tell the reader to run `lym reed window <worktree>`, but the verb's usage is `window <worktree-dir>` with exactly one argument (`internal/reedcli/window.go:127,159`). See finding 1.
6. **Commit messages and departures.**
   - The one commit, 4ea582266, has a `Root-Cause:` trailer naming the template-derived mode. The diff removes that mode. Covered.
   - There is no `Pattern-Departure:` or `Loosened-Check:` trailer.
   - Declared PATTERN changes: the directive declares none.
   - No stencil is changed.

**Findings**

1. **LOW, consistency, `docs/overview.md:1074`.** The manual check says to run `lym reed window <worktree>`, but the verb takes a worktree directory, `window <worktree-dir>`, so the argument is misnamed. Evidence: `internal/reedcli/window.go:127` (`Use: "window <worktree-dir>"`) and `:159` (`cobra.ExactArgs(1)`). Fix: write `<worktree-dir>`, or "the worktree's directory".

No other member of the affected set is left wrong.

**Tool calls**

1. Grepped for "built-in desktop", "place-window" and the `deploy_branch` doc sites, to find stale references and the docs of the area file's keys outside what the manifest read.
2. Read the area-file lines of `README.md`, `areacli/show.go`'s `describeArea`, and the area mentions in `desktophook`, to check whether `show` or any doc lists the area file's keys.
3. Grepped for `window_placement` across the docs, templates and stencils, to find descriptions of the key the manifest lacked.
4. Read the `Use:`/`Args:` lines of `reedcli/window.go` and grepped for leftover "built-in" claims, to check the argument the overview's manual-check step names.

I created no throwaway repository.
