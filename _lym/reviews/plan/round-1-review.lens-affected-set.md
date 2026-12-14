```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set. For each change a card makes, I traced what reads or asserts it outside the card and which cards cover that set.

**Per change: the set found, and the cards that cover it**

1. **`primeOfHub` moves to `hubgeom.PrimeOfHub` (card 1).**
   - Set: `machinecli` `hubSetupNeeds` (setup.go:74), `hubReferences` (forget.go:177) and the `hubStart` closure in `productionDeps` (cli.go:118); `internal/hubgeom/doc.go`; the `machinecli` deviation in `PATTERN-cli-cobra.md`, which already names `hubgeom`.
   - No test or doc names `primeOfHub`. The `loomcli` `primeOfHub` (ownercheck.go:39) is a different function and is not affected.
   - Covered whole by card 1.

2. **New hub-wide config module `view` (card 2).**
   - Set: `configreg.Modules`; `TestModules_SeedOnlyAndHubWideFlags` (configreg_test.go:168); `TestNames` and `TestRegistration_MatchesDeclarers`, which derive from the registry and need no edit; `TestModules_EveryTemplateKeyClassified`, where a cross-pair key leaves `LocalKeys` empty, so no `wantLocalKeys` entry is needed; `configStrictnessDegradingSet` (configstrictness_test.go:45); the Strictness list in `PATTERN-config-layers.md`; the package tree in `docs/overview.md`.
   - Also in the set: `configcli.buildConfigLong` (configcli.go:625), which embeds both the hub-wide list and every module name from the registry. It needs no edit, but `view` adds about 12 bytes to a `Long` the installed binary measures at 1976 bytes, against the 2000-byte cap in `clitree_test.go`. That should still pass, with little margin.
   - Covered by card 2.

3. **New root module `view` (card 7).**
   - Set: `root.AddCommand` in `newRoot`; `TestRegistration_AllModulesRegistered`; the `newRoot` walks in `clitree_test.go`; `excludedModules` in `sandbox_coverage_test.go`; the Modules list in `docs/overview.md`; the package-naming deviations in `PATTERN-cli-cobra.md`.
   - Also in the set: the "Available modules:" list in the root's `Long` (main.go:230). `clitree_test.go:149-153` requires that `Long` to name every mounted module.
   - Card 7 covers everything except that `Long` list (finding 1).

4. **New `lymdirs.HubViewDirName` (card 5).**
   - Set: `lymdirs/doc.go`; the Machine-wide state bullets in `PATTERN-lym-files.md`. No test pins the per-user state directory's names.
   - Covered by card 5.

5. **New unbounded wait `watchServer` (card 5).**
   - Set: `unboundedWaitFiles` in `daemonwakeups_test.go`; the Unbounded waits list in `PATTERN-daemon-wakeups.md`.
   - Covered by card 5. The card never names which file holds `watchServer`, so the list entry it adds is left to the implementer.

6. **New engine `internal/hubview` and CLI `internal/viewcli` (cards 3, 4, 6, 7).**
   - Set: the package tree in `docs/overview.md` (cards 3 and 7).
   - No pinned package list names `boardserve`-like engines; searched `cmd/lym` tests, the `lymcwd` enforcement test and the `reportengine` import allowlist.
   - The vendored `htmx.min.js`, `.css` and `.html` assets reach no repository scan: `scankit` walks `.go` files only (scankit.go:265).
   - Covered.

7. **The study's preamble set to acted-on (card 7).**
   - Set: the preamble of `docs/research/gui-contents-research.md` and its entry in `docs/research/README.md:57-58`.
   - Covered by card 7.

8. **The glossary line (card 8).**
   - Readers of `glossary.md` are `heddleengine/shipped.go` and `heddlecli`, which embed and render it. No test pins the glossary's terms.
   - Covered by card 8.

**Findings**

1. Severity LOW, class consistency.
   - Location: card 7 (`_lym/plan/07-viewcli-verbs.md`), the `cmd/lym#newRoot` Extends.
   - Summary: card 7 mounts `viewcli.Command()` but does not add `view` to the root `Long`'s "Available modules:" list. Every other set member is covered. The `clitree_test` check `strings.Contains(root.Long, child.Name())` still passes, but only by accident: the word "reviewed" in the `Long`'s first sentence contains "view". So the root help would never list the module while the guard reads green.
   - Evidence: `cmd/lym/main.go:217-230` (the `Long` text, including "a reviewed change" and the module list without `view`); `cmd/lym/clitree_test.go:144-155`.
   - Fix: card 7's `newRoot` change also adds `view` to the "Available modules:" list in `root.Long`.

**Tool calls**
1. Grep across internal, cmd and docs for board-verb enumerations, `"hibernate"` module-name pins in tests and readers of `glossary.md`. The manifest held no search for pinned lists outside the files it read.
2. Grep of `internal/lymcwd/enforcement_test.go` for package and glossary lists. The previous search pointed there, and the manifest had not read it.
3. Grep for test lists naming `boardserve` or `BoardServeDirName`, to find pinned engine or directory lists the new package or directory would need to join.
4. Read of `buildConfigLong` in `internal/configcli/configcli.go` and grep of its tests. The manifest named its hub-wide help only by a grep line, not its text or its size.
5. `lym config --json`, to measure that command's current `Long` against the 2000-byte cap.
6. Grep of `scankit`'s walked extensions, to learn whether repository scans reach the vendored `.js`, `.css` and `.html` assets.

No throwaway repositories created.
