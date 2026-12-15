```yaml
lens: affected-set
outcome: reported
```

The affected-set lens found no findings: every change's affected set is covered by some card.

**Per change: the set found, and the cards that cover it**

- **ViewEntry and ViewProject gain fields (card 1).**
  - Readers: `board.html` ignores unknown keys; `view_test.go` TestRenderBoardData builds ViewProject literals at line 144 (card 1); the `boardserve` tests (card 6 deletes them); `beammodes_test`, `sync_integration_test` and `replay_test` only check that `board-data.js` exists or carries `entry.account`.
  - Covered.
- **The board-config wiring moves to `internal/hubboard` (card 2).**
  - The only reader of `setLayoutSeams`, `setForeignHubSeams`, `listedHub`, `hubEntries` and `hubPathOf` is boardcli's `cli.go:187-188`, which card 2 edits. No boardcli test calls them directly.
  - Covered.
- **`listHubs` and `readHub` change signature (cards 3 and 12).**
  - Callers: `viewcli/cli.go:183` serveOptions, `hubs_test.go:138` TestListHubs and `runpanels_test.go:46` TestRunPanels; `readHub`'s one caller is `listHubs`.
  - Card 12 lists all of them. Covered.
- **`panels()` and `template.yaml` gain the Board and Cost entries (cards 3, 12, 13).**
  - Readers: TestValidateLayouts (all three cards). No test counts the template's layouts or asserts the panel list in servePanel's refusal; `viewconfig` has no tests.
  - Covered.
- **`WriteLauncher` signature, `openDeps` and `runOpen` (card 5).**
  - Callers: `viewcli/open.go:177` runOpen and `hubview/run_test.go:264` TestRun. Card 5 lists both.
  - Covered.
- **`refuseLayout` text (card 5).** No test asserts it. Covered.
- **`lym board open` behaviour and `refuseRunAgent` text (card 6).**
  - Readers: TestServeOpenRefusals, which asserts "the operator's tools" (card 6); TestBoardOpen integration (card 6); `boardcli/doc.go:8-9` (card 6).
  - The VS Code `board open` task in `vscode/config_test.go:127` and `ideengine/spawn_clean_integration_test.go:70` keeps its argv, so it is unaffected.
  - `README.md:127` says it opens the board as a page in the browser, which still holds.
  - Covered.
- **`lym board serve` removed (card 6).**
  - Every string naming it in production code, stencils or skills is in files card 6 deletes or edits (`serveopen.go`, `boardserve/run.go`, `boardcli/doc.go`). The remaining mentions are under `docs/research/`, which the removed-verbs scan does not walk.
  - No `cmd/lym` test names the `board serve` argv.
  - Covered.
- **`internal/boardserve` removed (card 6).**
  - References: `lymdirs/dirs.go` BoardServeDirName (card 6); `runproc/record.go` RoleBoardServer comment (card 7); `cmd/lym/daemonwakeups_test.go` list (card 6); `pattern/PATTERN-daemon-wakeups.md:27` (card 6); `docs/overview.md:311` (card 6).
  - The `docs/research/` mentions are dated study records, and card 14 leaves them as they are.
  - Covered.
- **`BoardRevision` removed (card 6).** Readers: the `view_test.go:247` row (card 6), `doc.go:251` (card 6), the `view.go` header (card 7) and the `boardserve` run tests (deleted). Covered.
- **`board.html` cut to file mode (card 7).** Readers: TestViewerPage and the `beammodes_test` check of `entry.account`. Card 7 cites both and keeps what they assert. Covered.
- **File renames (card 8).** The only things naming the old files are each file's own header comment, which card 8 changes. No ratchet or list names `serveopen.go` or the test files. Covered.
- **CostReport and CostOptions gain fields (cards 10, 11).** The only reader is reportcli's cost verb, which prints named fields; no test compares a whole CostReport. Covered.
- **HubRun gains LiveSession and readAsking changes (card 12).** readAsking's only caller is readRuns, at two call sites, which card 12 edits. Covered.

Tool calls:
1. Searched docs, contracts, plugins and README for `board open`, viewer and `board.html`, plus callers of the moved hubboard functions and references to the renamed files: the manifest had no search outside the code.
2. Searched tests for the refuseLayout and panel-list strings, template layout counts, and board verb argv in help and `cmd/lym` tests: the manifest had no list of the tests asserting these.
3. Listed `internal/viewconfig` and the TestValidateLayouts location, and searched for fixtures reading `board-data.js`: the manifest had no list of the template's or the projection's readers.
4. Checked boardengine tests for exact ViewEntry and ViewProject comparisons: needed to know whether the added fields break whole-struct asserts.
5. Searched for callers of `WriteLauncher`, `runOpen` and `openDeps`, and for docs naming the board server: the manifest held the definitions but not every caller.
6. Searched `cmd` and `internal` for the `board serve` and `board open` argv and spawns: needed to find readers outside boardcli and viewcli.

I created no throwaway repository.
