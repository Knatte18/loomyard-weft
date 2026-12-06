```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I found what each change in the diff forces outside its own lines and checked whether the diff covers it.

**Per change: the affected set, and whether it is covered**

- `hold(farm, toolchains, conn)` signature: its one caller, `accept.go:122`, passes `hello.Toolchains`. `drop` clears `Held`. The farmlisten `doc.go` state paragraph names both fields. Covered.
- `WorktreeDependencies(..., toolchain)` and the new `LocalCause`: callers are `farmchoice.go:246` and `:255`. The test is `TestWorktreeDependencies`. Docs are `farmlisten/doc.go`, `farmdoc.go:172-177` and the gate-farm.md local causes. Covered.
- `hubToolchain.callerToolchain(programs []string)`, `carriedFiles` and `anchorWayForward`: all implementations in `language.go` are updated, and `provision.go:72` calls through `row.callerToolchain`. `writeToolchainRoot` consumes `carriedFiles`, and the docs list for the toolchain kinds names `uv-python`. Covered.
- `listenerDrainCause` with toolchain parameters: its one caller is in `farm.go`. Tests are in `TestListenerDrainCause`. Docs are farm.go's help text, `farmdoc.go:95`, `gate-farm.md:189-190` and `overview.md:1170`. Covered.
- The socket.go run-start check now admits a toolchain the farm's Hello reports holding: `farmlisten/doc.go:39-41` is updated. Covered.
- `worktreeTree.Toolchain` gives a `toolchainStaysLocal` fallback: `runFarmAttempt`'s doc and `farmdoc.go:177` describe it. Covered.
- `farmBar` checks `dependencyCause`: the farmBar doc comment, `farmdoc.go:175-176` and a `TestFarmBar` row. Covered.
- New `langtable` kinds `uv-python` and `uv-lock`: they are in the name lists, in all five registries, in the `docs/languages.md` kinds table, in the langtable tests and in the PATTERN-language-table registry list, which is unchanged and still correct. Covered.
- The python row's farm block: covered by `TestShipped_FarmBlocksOfEachFarmLanguage`, `TestRunSettings` and the docs. One gap: the docs leave `UV_PYTHON_DOWNLOADS` out (finding 3).
- New lymdirs constants `FarmPythonWheelsDirName` and `FarmFetchedWheelsDirName`: used by `farmserve` and `gatecli`. Their doc comments misattribute the fetch (finding 1).
- The new trim item kind `itemHeldWheels`: `removeItem` handles it, `farmserve/doc.go` describes it, and trim tests cover it. Covered.
- Wheel-root layout in farmwire: `dependencyLayouts` entry, `farmwire/doc.go`, `farmserve/doc.go` and the `TestHeldFiles` / `TestIsDependencyFile` rows. Covered. The change description is stale on the layout (finding 2).
- PATTERN-sole-parsers gains the held-marker entry. The directive declares no PATTERN changes, so nothing is required to land. Covered.
- `template.yaml` comment on `farm.toolchains` names python. Covered.
- File-length cap: every changed production file is under 1000 lines (`run.go` 989, `farmattempt.go` 820). Covered.
- Commit trailers: two `Loosened-Check:` trailers, in c17a1de98 and 86f094168. I left judging them to the tests lens and the handler. The range has no `Pattern-Departure:` trailer.

**Findings**

1. LOW, consistency. `docs/gate-farm.md:197` (also `docs/python-hub.md:193`, `internal/lymdirs/dirs.go:245` and `:417`, `_lym/landing/summary.md:37`).
   - The docs and the change description say the farm listener fetches and keeps the wheels. The fetch runs in the gate-call process: `runFarmAttempt` calls `tree.Dependencies` (`internal/gatecli/farmattempt.go:507` and `:520`), which calls `DependencySource.Archive`, which calls `holdWheels`/`fetchWheel` (`internal/farmlisten/uvlock.go`).
   - Fix: say "this machine" or "the gate call" fetches the wheels.
2. LOW, consistency. `_lym/landing/summary.md:38`.
   - The change description gives the marker path as `held/&lt;normalized name&gt;/&lt;version&gt;`. Since ebc46e72d it is `held/&lt;name&gt;/&lt;version&gt;/&lt;cpXY&gt;`, one marker per CPython (`internal/farmwire/dependency.go`, `WheelHeldFile`, which returns `wheelHeldDir + "/" + name + "/" + version + "/" + pythonTag`).
   - Fix: update the description to name the per-CPython marker.
3. NIT, consistency. `docs/languages.md:66-67` (also `docs/python-hub.md:304-305`, `internal/farmserve/doc.go:307-308`).
   - Each of these lists the python row's run settings but leaves out `UV_PYTHON_DOWNLOADS=never`, which the row sets (`internal/langtable/languages.yaml`, in the python `run_settings`).
   - Fix: name it, or say "such as" in front of the list.

**Tool calls**

1. grep of the docs, package `doc.go` files, lymdirs, the template, PATTERN and the summary for stale language-list and fetch wording: my context had not searched those docs.
2. `wc -l` of the changed production Go files: I needed the file-length cap check.
3. grep of the gatecli and gate-farm toolchain refusal and drain wording, plus the callers of the changed signatures: my context lacked call sites outside the diff.
4. grep of drain wording in docs, overview and package docs: to check the drain-cause docs are complete.
5. grep of the docs for the hub `.lym/farm` layout listing: to check whether a layout table needed the new wheels directory.

I created no throwaway repository.
