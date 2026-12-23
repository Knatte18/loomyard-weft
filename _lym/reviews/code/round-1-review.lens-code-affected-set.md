```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside its own lines.

**Affected set, per change**

1. `Desktop.Add` takes `hubs []Hub`.
   - Production callers: `dobbyengine/launcher.go:72` and `machinecli/start.go:420`. Covered.
   - Test callers: `desktoplauncher_test.go:84,96,265`, `launcher_test.go:142` and `start_test.go:676`. Covered.
   - `claudecli/machine.go` calls only `AddAccount` and `RemoveAccount`, whose signatures and titles are unchanged. Nothing to change.
2. A `.cmd` hub launcher's file name now carries the full name.
   - Everything that builds or reads the name goes through `hubPath` or `hubLaunchers`. `Remove`, `Shortnames` and `removeGoneLaunchers` all follow. Covered.
   - No code, doc or stencil outside the package names `lym-hub-<shortname>.cmd`. The other `lym-hub-` hits in `shellguard` tests are tmux sockets.
3. The title is now the full name, with the shortname added when it is shared.
   - Docs: `desktoplauncher/doc.go`, `machinecli/doc.go`, `dobbyengine/doc.go` and `docs/overview.md:1180`. Covered.
   - The overview tree lines 401 and 423, and `cmd/lym/sandbox_coverage_test.go`, describe launchers without titles. Still true.
   - The `lym machine start` help (`cli.go:243-246`) says when launchers are written and removed, and nothing about the title. Still true. Commit 778c2d047 dropped the added sentence for the length cap, and `machinecli/doc.go` keeps the fact.
4. A launcher's hub is read from its content, not its file name.
   - Readers: `Shortnames` in `removeGoneLaunchers` (`start.go:453`) and `launcherStands` in the dobbyengine tests. Covered; the result is still sorted by shortname.
5. `dobbyengine.Launcher` gains a `Hubs` func field.
   - The struct is no longer comparable, and the one test that used `!=` is rewritten. Covered.
   - The production constructor is `battencli/catchup.go:257`, which sets it.
   - `launcher_test.go:146` leaves it nil, but only the catch-up removal runs there and it never calls `Hubs`. Correct.
   - `beamcli/dobbydeps.go:426`, `adoptcli/deps.go:104` and `catchup.go:79` get it through `HubCatchUp`. Covered.
6. `hubregistry.HubName` is new.
   - Callers: `catchup.go:293,296` and `start.go:209`. Covered.
   - The package doc `hubregistry/doc.go` describes the repository identity and says a hub without a GitHub origin has no repository name. Still true, but it does not mention the new display name. See finding 2.
7. New imports.
   - `dobbyengine`'s allowlist already holds `desktoplauncher` (`seam_enforcement_test.go`). Covered.
   - `battencli` newly imports `desktoplauncher`, `hubregistry` and `standalonestate`. My search found no import allowlist for it, and its PATTERN-cli-cobra entry names only its engine packages. Nothing to change.
8. PATTERN changes: none declared, and I found no PATTERN entry or background file that describes launcher naming. No stencil is touched.
9. Commit messages: no `Pattern-Departure:` trailer, and none needed from what I read. The messages match the diff.

**Findings**

1. NIT, consistency, `internal/battencli/beamflow_integration_test.go:502`
   - Summary: the subtest `LauncherNamesTheHubsBoardDirectoryAndTestShortname` now also asserts the live-hub list with the full name, so its name says less than it checks.
   - Evidence: lines 502-512. The parent test's doc comment at line 487 was updated to add "full name", but the subtest name was not.
   - Fix: rename it, for example to `LauncherNamesTheHubsBoardDirectoryShortnameAndFullName`.

2. NIT, consistency, `internal/hubregistry/doc.go:18`
   - Summary: the package doc says a hub without a GitHub origin has no repository name and stops there. The package now also offers a display name for every hub, falling back to the directory name.
   - Evidence: `doc.go:16-18` against `repository.go:55-63`.
   - Fix: add one sentence saying the package also gives each hub a display name, the repository's name without the owner, or the directory's name when it has none.

**Tool calls**
1. Read `hubregistry/doc.go` and searched docs, pattern and `cmd` for launcher and registry mentions. The context lacked the package doc and those searches.
2. Searched for every `Launcher{` constructor and every `Add`, `Remove` and `Shortnames` call, and read the dobbyengine import allowlist. The context had only partial grep output.
3. Read PATTERN-cli-cobra's package-naming list and searched the rule documents for `battencli`. The context lacked the rules on the new imports.

I created no throwaway repository.
