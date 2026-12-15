```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set. Per change, the set I found and whether it is covered:

- **Board server removal (`internal/boardserve`, `lym board serve`, `board.html` served mode):** covered, except for one stale line.
  - `internal/boardserve` is gone, and `BoardServeDirName` has no remaining reference.
  - No code, test, stencil or non-research doc references `boardserve`, `board-serve` or `/api/board`.
  - `cmd/lym/removedverbs_test.go` lists `lym board serve`.
  - `daemonwakeups_test.go`, `pattern/PATTERN-daemon-wakeups.md`, `docs/overview.md`, `boardcli`'s `doc.go`, `boardengine`'s `doc.go` and `view.go` are updated.
  - The old open and serve tests are deleted and replaced.
  - Hits left in `docs/research/*` are historical reports, not rule documents.
  - Not covered: `README.md:127` (finding 1).
- **`BoardRevision` removal:** covered. No caller is left, and its test and the `view.go` header comment are updated.
- **`RoleBoardServer` kept:** covered. The `runproc` doc and comment are reworded, and `end_test.go` still uses the role.
- **`lym board open` now opens the Board layout (`viewcli.Open`, `WriteLauncher` gains a layout argument, `/auth` takes `layout`):**
  - Covered: the `WriteLauncher` caller in `run_test.go` and the `serveAuth` test. `docs/hub-view.md` and `docs/overview.md` describe it. The vscode "board open" task runs the same verb, unchanged.
  - Not covered: `README.md:127` (finding 1).
- **`internal/hubboard` extracted from `boardcli`:** covered. The `PATTERN-cli-cobra` background lists `reportcli`, `reportengine` and `hubboard` for `viewcli`, and `docs/overview.md` lists the package. No second copy of the wiring remains in `boardcli`.
- **Declared PATTERN changes:** all seven land in `PATTERN.md` with the declared text. The new `pattern/PATTERN-hub-view.md` exists and links the tests that hold each clause. `cmd/lym/browserserver_test.go` is the tier0 scan. The two PATTERN-cli-cobra and PATTERN-daemon-wakeups backgrounds are updated, and the PATTERN.md size matches the decision's byte target.
- **File length:** every new `hubview` file is under 1000 lines. The `filelength_test.go` ratchet entries for `boardcli/cli.go` and `boardengine/render.go` are lowered to the new counts.
- **New layouts in the `viewconfig` template:** covered. `layout_test.go` expects the new segments and panel list, and `docs/hub-view.md` and `docs/design/gui/spec.md` describe the layouts and their panel sizes.
- **Board view fields, cost aggregates, `LiveSession`, `claude-accounts.md`:** covered. `view_test.go` and the `reportengine` tests are extended, `reportengine`'s `doc.go` is updated, and the Board panel is added to `docs/reference/claude-accounts.md`.

Findings:

1. NIT, class `consistency`. `README.md:127` still reads "Open the board as a page in your browser." The verb now opens the hub view at its Board layout, and a README row that describes it is not updated in the diff. Evidence: `README.md:127`, against `internal/boardcli/open.go:47-60`.

No other member of the affected set is left wrong.

Tool calls: one `Bash` call that ran several greps. They covered the `board open` references, leftover `BoardRevision` and `/api/board` strings, the kit-enumerating docs, the `PATTERN-cli-cobra` and `PATTERN-hub-view` backgrounds, and the removed-verb scan. My context lacked the repo-wide references outside the diff. I created no throwaway repository.
