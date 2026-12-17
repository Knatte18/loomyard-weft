```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, what it forces outside the touched lines, and whether the diff covers it.

**Per change: the set found**

| Change | Set | Covered? |
|---|---|---|
| `farmserve`, `farmlisten`, `farmwire`, kit and lease client moved to `lymnet` | daemon-wakeups list and doc | yes |
| | `pattern/` gate-farm, lym-release, sole-parsers, language-table | yes |
| | literal scan exemptions, networkowner allow list, gitrepo pinned list, route guard | yes |
| | `doc.go` headers | one stale (F1) |
| | guards rooted at `internal/` and `cmd/` | one loses reach (F2) |
| | `docs/research/*` paths | dated studies, left as is |
| Farm modes moved into `farmserve.RunMode` / `ModeArgs` | `main.go`, `farm.go`, `farmwatch.go`, cli-cobra background | yes |
| Job interface, `farmfacts`, netlog sink | `main.go` sink wiring, leaf-packages entries for `farmjob`, `farmlang`, `sshdest` | yes |
| New starter package and its test starts | tier-purity banned tokens, testkit enforcement, test-isolation and test-speed backgrounds | yes |
| `lymdirs` farm names aliased to `netdirs` | lym-files background references; `FarmToolchainDirName` deleted, as its `Pattern-Departure` trailer announced | yes |
| Declared PATTERN changes | the `PATTERN.md` entry lines I compared, and the new network-module entry and background | landed |
| Package docs | `docs/overview.md` package tree, `docs/languages.md` | yes, by search hits; full doc diff not read |

**Findings**

F1. LOW, `consistency`, `lymnet/farmserve/doc.go:1`
- The moved file's header still reads "doc.go carries the package-level doc comment for internal/farmserve."
- The package is now `lymnet/farmserve`, so the diff leaves the comment naming a path that no longer exists.
- Evidence: `git grep` hit at `lymnet/farmserve/doc.go:1`.

F2. LOW, `design`, `internal/lymcwd/enforcement_test.go:676-684`
- The fabric-vocabulary guard no longer reaches the moved farm code, and no trailer says so.
- It applies the bare weft/warp check only to tests, `internal/` and doc roots, and the host-phrase check only to non-test files under `internal/` and `cmd/`.
- The listener, server, protocol and kit sources sat under `internal/` at the base. Under `lymnet/`, their `.go` files now return early at `if !bareScope && !hostScope`, except `_test.go` files for the bare check.
- Evidence: lines 676-684 as read, with `lymnet` matching neither `inInternal` nor `first == "cmd"`. I did not check whether `lymnet` counts as a doc root (`fabricvocab.IsDocRoot`), or whether any moved file would fail the check today.
- Fix direction: add the module's directory to the guard's `.go` scope.

**Tool calls**
1. `git grep` for old paths: the manifest held no repo-wide reference search.
2. `git grep` over docs and rule files for changed symbols and packages: same reason.
3. `git diff` of `PATTERN.md`, `docs` and several `doc.go` files: the manifest held only the `pattern/` diff. The output was truncated to a preview, so I did not rely on the doc part.
4. `git grep` for guard scan roots and `scankit.SourceRoots`: unchanged guards were not in the manifest.
5. `git grep` in `lymnet` sources and `pattern/` for stale lym references: not in the manifest.
6. The `Rule:` lines and `PATTERN.md` entries, the three narrow-root guards, and the `lymdirs` farm constants: none were in the manifest.
