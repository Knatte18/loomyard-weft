```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, checking what the diff's changes force outside the lines it touches.

**Per change, the set found**

| Change | Set | Covered |
|---|---|---|
| `InstallWorkspaceContent`/`WorkspaceContent` replaced by `SetWorkspaceBuilder`/`ideengine.Workspace` | `cmd/lym/main.go`, the seam list in `prerunseams_test.go`, ideengine spawn tests, beamcli test, `fabricengine/doc.go` | Yes, except the `prerunseams_test.go` doc comment (finding 1) |
| No builder means no workspace file | `boardengine` literal mutation list, fabricengine literal lists, readers outside fabric (beamcli installs the builder; `machinecli` only compares the path; the `cmd/lym` binary installs it) | Yes |
| `Add` requires the run-records paths | `AddOptions`/`Add` doc, seam test row, CLI callers through the installer, `fabricengine/doc.go` "Required seams" | Doc section not updated (finding 2) |
| `shedrun.RunsRootRel` cut from `Add` | `pattern/PATTERN-shed-driver.md` | Yes |
| `lymWrittenInPrime` reads `builder.Written` | clone tests, `fabricengine/doc.go` reset section (still true with the builder lym installs) | Yes |
| Add-parent and clone refusals become `*fabriccore.Refusal` | printed text (`Refusal.Error`), type consumers outside core and engine (none found) | Yes |
| Removed helpers, tests and `rollbackAdd`/`rollbackSwitch` | `.go`, pattern and contracts references | No stale name found by the searches |
| Writes moved from `clone.go` to `cloneflow.go` | uncontained-write allowlist | Yes |
| Hub workspace behaviour as the lym binary shows it | `docs/overview.md` | Still true |
| Seam recorder moved to `fabrickit` | `fabrickit/doc.go` | Yes |
| Declared PATTERN changes | none declared in the directive | Nothing to check |
| `Pattern-Departure:` trailers | none in the range | Nothing to check |

**Findings**

1. **LOW, consistency**, `cmd/lym/prerunseams_test.go:19`: the doc comment of `TestPersistentPreRunE_InstallsSeams` still says the "workspace-content hook" must be installed. The diff removed that hook and changed the same test's wanted call to `fabricengine.SetWorkspaceBuilder`.
   - Evidence: `cmd/lym/prerunseams_test.go:19` against the changed `want` list at line 55 (diff piece `001-cmd-lym.diff`).

2. **LOW, consistency**, `internal/fabricengine/doc.go:334`: the "Required seams" section says "A pull and a pair push refuse up front a process lacking the run-records paths". `Add` now does so too (`refuseUnsuppliedSeams(fabriccore.SeamRunRecordPaths)` in `runAdd`), and the section omits it.
   - Evidence: `internal/fabricengine/doc.go:334`; `runAdd` in `internal/fabricengine/add.go` (diff piece `011`).

**Tool calls**
1. Grep for removed test and step names and for pattern references to changed files: the manifest held no repository-wide search for these.
2. Grep of `internal/vscode`, the ideengine package doc and `fabricengine/doc.go` seam and editor mentions: only the hub-workspace span of `doc.go` had been read.
3. `docs/overview.md` workspace section: only grep hits were in context.
4. `doc.go` "Required seams", `requiredseams.go`, the `fabriccore` seam constant and the `prerunseams_test.go` header: none had been read.
