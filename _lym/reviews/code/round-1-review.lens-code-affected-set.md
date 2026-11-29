```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what calls, reads or asserts the changed thing, and flag anything the diff leaves wrong.

**Per change, the set found:**

1. **Removal of `planglyph.NewIndex`** (`internal/planglyph/index.go`).
   - Callers: every caller in `internal/loomcli`, `internal/loomshed`, `internal/webstercli`, `internal/websterengine` and `internal/planglyph` is moved in the diff. A grep of `.go` and `.md` files finds no other Go caller. Covered.
   - `internal/planglyph/doc.go:24` now names `NewSlottedIndex`. Covered.
   - The allowlist reasons in `cmd/lym/treesitterlink_integration_test.go:20,21,26` are updated. Covered.
   - The guard allowlist in `cmd/lym/testonlycode_linux_test.go` has no `NewIndex` entry, so no stale entry is left to fail as "matches no unreachable function". Covered.
   - Searches of non-Go files (`git grep -- ':!*.go' ':!docs/research'`) and of `_bolt/_lym/specs` find no mention. Covered.
   - `docs/research/no-fake-other-modules/webster-shed.md:23,44,59,71,96` still name `planglyph.NewIndex`. This is a survey table recorded at a point in time, the measurement-report kind of document, and the summary names it on purpose. Not a finding.
   - `PATTERN.md` and `pattern/` hold no mention. Covered.
2. **`NewSlottedIndex`'s doc comment now carries the forwarding and matcher contract.**
   - The statements match `index.go:59-117`. `ValidateFormat` and `ValidateRework` run `CheckCardFabricReference`; `ValidateDispatch` does not. Covered.
3. **`defaultTypesLoader` moves from `typesload.go` to `testmain_test.go`, declared as `failingTypesLoader{}`.**
   - Readers: `internal/planglyph/planglyph_test.go:23,29,34`, `index_test.go:58,251` and `delta_integration_test.go:122`. All are in `planglyph`'s own test binary, where the base `TestMain` already swapped the loader to `failingTypesLoader{}` in every tier. The loader these tests get is unchanged. Covered.
   - Tagged tests that need a real load already build `goListLoader{timeout: time.Minute}` directly (`glyphchain_integration_test.go:501,563,572,656`, `glyphchain_test.go:1085`), so they don't depend on the moved variable. Covered.
   - The `typesload.go` comment "the loader the exported plan gate entry points use" is removed with the variable. No other mention of exported entry points is left in `internal/planglyph`. Covered.
4. **Test callers outside `planglyph` switch to `NewSlottedIndex(…, nil, "", nil)`.**
   - This builds `goListLoader{timeout: typesLoadTimeout, progress: nil}` with nil `slots`. That is the old `defaultTypesLoader` value in those binaries, and `Progress.Report` drops a nil callback (`internal/planindex/planindex.go:84-88`). No test there asserts on the loader. Covered.
5. **Commit messages and departures.**
   - Neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: no check is loosened, and the record asks for no bug fix beyond the removal. The `5b0f3f33c` message claims "builds the same unslotted go list loader", which items 3 and 4 bear out.
6. **Declared PATTERN changes.** The directive declares none. Nothing to land.

**Findings:** none.

**Tool calls:**
1. `git grep` over non-Go files, excluding `docs/research`, plus a grep of `_bolt/_lym/specs` and of `internal/planglyph` for unslotted or exported-entry wording. The earlier grep in my context covered only `.go` and `.md` files and left out the specs directory.
2. `glyphchain_integration_test.go:550-580` and `git grep goListLoader{` in `internal/planglyph`. I needed to confirm that tagged tests build a real loader on their own rather than through `defaultTypesLoader`.
