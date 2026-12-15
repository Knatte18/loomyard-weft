```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, mapping each change to its decision and each decision to its changes. No tool calls were needed.

**Per change: decision traced to**

- Board panel, forms and templates (`internal/hubview/boardpanel.go`, `boardforms.go`, `templates/board.html`, `view.js`, `view.css`): D12 (Board layout as one panel, B1–B5).
- Board write route (`boardwrite.go`, `server.go` route, `panel.go` board field, `pages.go` `panelRequest`/`refuseSmallPanel`): D12 (writes in process, revision check, 409, queue move/park/unpark/priority).
- `boardengine/view.go` projection fields, `atText`, `ParentBeam`, `BoardRevision` removal: forced by the Board panel, which needs these README facts. The `BoardRevision` removal follows from the served mode going away. Both are forced edits.
- `board.html` cut to file mode and `render.go` `atCell`: D12 (file mode kept, served mode removed).
- `internal/hubboard` and the `boardcli` wiring move: "Added after Discussion" (`internal/hubboard` holds a hub's board-config wiring).
- `boardcli/open.go`, `viewcli.Open`, `WriteLauncher` layout argument, the `/auth` `layout` parameter, `refuseLayout` wording: D12 (`lym board open` opens the Board layout). The `refuseLayout` change is forced by the new layout path.
- `boardserve`, `serve`, `serveopen`, opener files and tests deleted, plus `lymdirs.BoardServeDirName`: D12 removal. `runproc` role comments reworded: D12 (role kept).
- `viewcli/board.go`, `costs.go`, `hubs.go`, `runs.go` (`LiveSession`): "Added after Discussion" (`internal/viewcli` joins the run's packages) and D14 (cost reader). `LiveSession` serves the dot in the cost-live panel.
- `reportengine` by-day aggregate (`costdays.go`): D14 (C3).
- `reportengine/costruns.go` (`RunCost`, `Live`, `CostOptions.Live`): D14 (C1, C2, C5, C6). The by-day aggregate for live runs needs `Live`. Per-run costs are not named in the record's D14 text but are needed for C1/C2, which D14 lists. Forced.
- Cost panels, templates and CSS (`cost*.go`): D14.
- `viewconfig/template.yaml` Board and Cost layouts: D12 and D14.
- `PATTERN.md` and `pattern/PATTERN-hub-view.md`: PATTERN-hub-view and the arbiter/parent shortening entries.
- `pattern/PATTERN-cli-cobra.md`, `PATTERN-daemon-wakeups.md` edits: forced by the new viewcli imports and the board server's removal.
- `cmd/lym/browserserver_test.go`: PATTERN-hub-view tier0 scan (acceptance criterion). `removedverbs_test.go`, `daemonwakeups_test.go`, `filelength_test.go`: forced.
- `internal/testkit/formkit`, `hubview/owneronly_windows_test.go` (moved): forced test support, and the card 6 Delete/Create entry.
- `hubview/doc.go`, `docs/hub-view.md`, `docs/overview.md`, `docs/design/gui/spec.md`, research README and preamble: D18. `docs/reference/claude-accounts.md` adds the Board panel to the account view: forced doc.

**Per decision: changes that build it**

- D12: the Board panel and write route, the `lym board open` change, the board server removal, the `board.html` file mode, and the `runproc` role kept. All present.
- D14: `reportengine` costdays and costruns, the cost panels, the Cost layout, and the `viewcli` cost reader. Present.
- D18: docs/hub-view.md, spec.md, overview.md, and the research preamble and index entry. Present.
- Added after Discussion, PATTERN entries (shortened test-stand-ins, test-isolation, file-length, test-only-code, test-speed, research-preamble): all present in the `PATTERN.md` diff.
- Added after Discussion, `viewcli` and `hubboard`: present.
- Added after Discussion, card 6 gate and the Delete/Create entry: the move is in place, with the file now in `hubview`.

**Findings**

1. Severity LOW, class `scope`. Location `internal/boardengine/view.go` (the `ViewProject` fields `Owner`, `Created`, `Beam`, `Lane`, `Parked`).
   Summary: the diff adds these projection fields, which the plan's card 1 carries as the facts the README lays out. They trace to the Board panel, so no finding stands. I am recording this as checked and not a defect.
2. No decision without a change. No unrequested scope found.

I will report none of the above as BLOCKING or MEDIUM. The only finding is the LOW entry above, which on checking is not a defect: **no scope defects**.

Tool calls: none; the manifest already held everything this lens needed.
