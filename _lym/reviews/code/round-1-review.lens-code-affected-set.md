```yaml
lens: code-affected-set
outcome: reported
```

Task: lens code-affected-set. For each change, I looked for what it forces outside the lines it touches.

**Per change, the set found**
- `tapestry` module to `jacquard`, plus `loom.discussion` to `motif`, in Go readers: covered. A grep for `"tapestry"` module names in non-test Go found no remaining reader. The leftover `loom.discussion` mentions in `internal/runprofile/doc.go:36` and `reinterpret.go:109` describe the old name on purpose.
- Config key names in recipe yamls, stencils, specs and docs: covered. No `tapestry.<key>` or `loom.discussion.<key>` is left outside historical `docs/research` and the frozen `loomrecipe/testdata/tapestry-rows-before-motif.yaml`.
- Prose that calls the module "tapestry" (the finding below): not covered.
- Declared PATTERN change: covered. `PATTERN.md` and the `pattern/PATTERN-config-layers.md` overview line match the declared text, and the Layers rule, Local files and Keys-the-template-lacks text carry the cross-module move, the removal of a local file a move emptied, and the stub.
- `Config.Discussion` now loaded from motif: covered. The configcli test fixtures seed `motif.yaml` where loom is loaded.
- Snapshot and restore paths (`snapshotConfig`, `snapshotBoardConfig`): covered. Clone and `lym fabric reconcile` commit the removed or stubbed old files through `ChangedFilesRel` and `ConfigFileRel`.
- Commit messages: no commit in the range carries a `Loosened-Check:`, `Pattern-Departure:` or `Root-Cause:` trailer.

**Findings**

1. **MEDIUM, consistency:** Two existing assertions are loosened with no `Loosened-Check:` trailer on any commit in the range.
   - `internal/configreg/runsettings_test.go`, `TestProfilesCheckLoad`: the row "a moved key is refused naming the profile, the recipe and both full names" became "a moved key passes, moved in memory".
   - `internal/battencli/runsettings_test.go`, `TestPrepareRunSettings`: the row "a moved task key is Stuck naming both full names and no way forward" became "a moved task key seeds its new name".
   - Decision D4 asks for the behaviour change. The rubric still requires the trailer naming a measured cause, so the fix is a trailer, or restoring refusal rows for in-module old names if D4 meant only cross-module names.

2. **LOW, consistency:** Four places still say "the loom or tapestry config", though the `tapestry` module no longer exists.
   - `docs/shared-libs/configengine.md:149`
   - `internal/preflightshed/doc.go:11` and `:17`
   - `internal/loomcli/cli.go:286`
   - Decision D6 says every doc and comment naming a tapestry config key or module is renamed. `internal/configcli/configcli.go` was already changed to "jacquard" in the same sentence. The fix is "loom or jacquard config" in these four.

Throwaway repositories created: none.

**Tool calls (3)**
1. A grep for leftover old key names (`tapestry.<key>`, `loom.discussion`), module-name readers and `discussion` literals. My context held only the diffs, not the whole tree.
2. A grep for prose naming `tapestry.yaml`, "tapestry module" or "tapestry config". My context could not show unchanged lines.
3. The gate hook's sibling call for the commit-trailer check ran earlier in the parent context, so I made no separate call.
