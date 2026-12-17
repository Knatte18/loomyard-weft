```yaml
lens: forced-edits
outcome: reported
```

Task: forced-edits lens over the 18 cards. Every glyph I put through `lym quarry resolve` was found. The defects are below.

**1. BLOCKING — card 16, `lymnet/farmcaller/modules.go`: a new file holds a language literal and has no exemption.**
- The card copies `impactset.NestedModules` into `modules.go`. That code opens `go.mod` through a literal, `internal/impactset/modulepath.go:20` (`const goModFile = "go.mod"`).
- `go.mod` is a row base name at `internal/langtable/languages.yaml:16`.
- `TestLanguageLiterals_StayInTheTableAndItsAdapters` walks `lymnet/`. Card 16 gives `literalExemptions` "`lymnet/farmcaller` for the three dependency files" only, so this tier0 guard fails.
- `literalExemptions` needs an entry for `lymnet/farmcaller/modules.go`.

**2. BLOCKING — card 9, `DependencySource.Languages` becomes a `farmlang.Table`: two `gatecli` test files that build the struct are unlisted.**
- They assign `langtable.Shipped()` to the field, so the `gatecli` test package stops compiling.
- The sites are `internal/gatecli/farmattempt_test.go:222` and `internal/gatecli/farmattempt_integration_linux_test.go:91-92`.
- The card lists only `gatecli`'s production members, and its ImpactSummary names "eight call sites".

**3. BLOCKING — card 9, the bind refusal takes its key from `Options.AddrKey`: the test that asserts the key is uncovered.**
- `internal/farmlisten/run_test.go:190` (`TestRun`) wants `gate.farm.listen` in the refusal.
- Its options come from `farmkit.ListenerOptions`. The card says that builder sets `Toolchain` and a `ProvisionChannel`, never `AddrKey`. `TestRun` is not listed either.
- With the field empty, that assertion fails.

**4. BLOCKING — cards 12 and 14, `UseLanguages`: `farmlive`'s in-process server is never handed its languages.**
- Card 12 makes `servedLanguages` panic when none were handed in.
- Card 14's own-user flows run `farmserve.Run` inside the test process. The Intent describes `testmain_test.go` and `support_test.go` with no `UseLanguages` call.
- Either file must call it, for example with `gateslot.FarmFacts(langtable.Shipped())`.

**5. MEDIUM — cards 2, 4 and 11: new spawning functions are not registered with the tier-purity guard.**
- `cmd/lym/tierpurity_test.go:99-102` bans `lymbin.`, `spawn.Command`, `spawn.Run` and `gitstore.Run` in tier0 files.
- No card adds `spawn.Start`, `spawn.Output`, `gitstore.InitEmpty`, `TakePack`, `CheckOutTree`, `VersionLine`, or `farmstart`'s starts (`Install`, `Run`, `StartFarm`, `StartUnprivilegedFarm`, `StartSSHD`). A tier0 test in the module could then spawn unseen.
- A bare `farmstart.` token would not work, because card 12 uses `farmstart.Jobs` in the tier0 test `TestTrimRemovesEveryKindOfItem`. The entries must name functions.
- The matching list in `pattern/PATTERN-test-speed.md` ("Nor do the network module's `spawn.Command`, `spawn.Run` and `gitstore.Run`") is not listed on any card.

**6. MEDIUM — card 16: root functions lose their last production caller, and no card deletes or admits them.**
- A search outside the moving packages finds no non-test caller of these:
  - `gitrepo`'s `Repo.InitEmpty`, `Repo.TakePack` and `Repo.CheckOutTree`
  - `gitexec.VersionLine`
  - `langtable.Farm.Settings`
  - `lymdirs.FarmToolchainDirName`
- `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` reports each one, and `PATTERN-test-only-code` forbids it.
- The guard is `//lym:only upkeep`, so no task gate catches it.
- The plan needs a delete, with the tests of each, or an allowlist reason.

**7. MEDIUM — cards 7 and 16: `farmlang.ToolchainKinds` and `farmlang.DependencyKinds` have only test callers.**
- Every use the cards name is a test: the contract test, the registry tests and `layout_test.go`.
- `langtable`'s versions are reached through `kindNamed` (`internal/langtable/langtable.go:904`, `:908`). `farmlang` has no parser that would reach them.
- The same guard flags both. Card 16's edit of `testOnlyCodeAllowed` only removes entries, so it needs these two with their reason.

**8. LOW — card 16: the base-package table has no row for `langtable` in the moved tests.**
- `internal/farmserve/runner_integration_linux_test.go:227` and `internal/farmlisten/socket_integration_linux_test.go:108` use `langtable.ResultsJUnit`, which the module cannot import.
- Neither card 15 nor card 16 says they take `farmwire.ResultsJUnit`.

**9. LOW — card 1: `pattern/PATTERN-cli-cobra.md:82` is missed.**
- That line lists the packages `peercli` calls. Card 1 makes `peercli` call `sshdest`, and the card does not list the file.

Tool calls:
- Read `impactset/modulepath.go`, the tier-purity tokens, the `spawn.SetLog` and `closeOnExec` callers, and the `doc.go` files: my context held only summaries of them.
- Searched for users of `farmlisten.Options`, `DependencySource`, the update-test helpers and the bind key: context lacked the full caller set in tests.
- Searched pattern files, docs and `cmd/lym` tests for `lymnet`, `lymbin` and kit mentions, and for tests asserting `gateslot:` error text: the earlier reference list covered only the four moving packages.
- Ran `lym quarry resolve` on 22 listed glyphs and searched `gatecli` and `hubview` tests for `farmserve` use: the glyph index I had left out external test members and other packages.
- Searched for remaining production callers of the root functions the module replaces, and for `go.mod` in the language table: context listed the farm packages' calls, not who else calls them.
