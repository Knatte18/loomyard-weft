```yaml
lens: repo-invariants
outcome: reported
```

Lens: repo-invariants. For each card I checked test seams and tier tags, the doc text the card would make false, and whether the card can pass its gate in the order planned.

**Per card**

- **Card 1, board-view-fields**
  - Seams: no reflective test covers `ViewEntry` or `ViewProject`. Held.
  - Docs: the `board-data.js` passage in `boardengine/doc.go` is covered (Extends). Held.
  - Order: `render.go` shrinks while staying over the cap, and its ratchet entry is lowered. The file-length test requires the entry to match exactly (`cmd/lym/filelength_test.go:83-87`). Held.
- **Card 2, hub-board-config**
  - Docs: `boardcli/doc.go` is edited and `hubboard/doc.go` created. Held.
  - Order: the new imports form no cycle (go list deps). The `cli.go` ratchet entry is lowered. Held.
- **Card 3, board-panel**
  - Seams: the new `Hub.OpenBoard` field has no reflective test over `Hub`. The viewcli tests don't use reflect, and run_test's reflect isn't over `Hub`. Held.
  - Tiers: `board_test.go` is one tier, tier0. Held.
  - Docs: hubview `doc.go`, viewcli `doc.go` and the viewcli bullet in `PATTERN-cli-cobra.md` are listed. Held.
- **Card 4, board-writes**
  - Tiers: `boardwrite_test.go` is tier0 and `boardwrites_linux_integration_test.go` is tier1, each with one tier. Held.
  - Docs: `hubview/doc.go:28` ("The autonomy switch is the one write the server makes by calling its Hub rather than the action table") becomes false. Card 4 edits `doc.go` and states that board writes run in process. Held.
- **Card 5, open-at-a-layout**: `WriteLauncher` has two callers, `viewcli/open.go:177` and `hubview/run_test.go:264`, and the card targets both. Its doc edits are listed. Held.
- **Card 6, retire-board-server**
  - Docs: `PATTERN-daemon-wakeups.md:27`, `boardengine/doc.go:251`, `boardcli/doc.go:8` and `docs/overview.md` are listed. `lymdirs` has no doc mention to change. Held.
  - Order: the `unboundedWaitFiles` and ratchet entries are handled. Deleting `BoardRevision` leaves the `view.go:4` header stale until card 7, which comes After 6, fixes it. Held.
  - Removed-verb guard: **broken**, see finding F1.
- **Card 7, board-html-file-mode**: `runproc/doc.go:9` and the `RoleBoardServer` comment are listed. After card 6 the role is a constant only tests read, but `PATTERN-test-only-code` binds functions only. Held.
- **Card 8, board-open-file-names**: only file names and header file names change. Held, apart from F1.
- **Card 9, pattern-hub-view**
  - The new `PATTERN.md` size is 15561 bytes, against the headroom of 15564 (`internal/pattern/check.go:16-19`). Held.
  - Both background files already hold what the shortened lines drop:
    - `pattern/PATTERN-test-stand-ins.md:77-80` keeps the rebuilt-recording mark and the no-note rule;
    - `pattern/PATTERN-test-isolation.md:197` names `lymbin.StartFarm` and `StartUnprivilegedFarm`.

    Held.
  - Tiers: the new test is tier0 with a `//lym:guard` marker. Held.
  - Order: the scan finds `http.Server` only in `hubview/run.go:157` once boardserve is gone. Held.
- **Cards 10 and 11, cost-by-day and cost-per-run**
  - The imports stay within `allowedImports` (shedrun, gitrepo, fabriclayout), per `reportengine/seam_enforcement_test.go`. Held.
  - `reportengine/doc.go` is extended. `reportcli/doc.go:73` stays true because the output keys don't change. Held.
- **Card 12, cost-day-and-live-panels**
  - Every caller of `listHubs`, `readHub` and `readAsking` is targeted: `cli.go:183`, `hubs_test.go:138`, `runpanels_test.go:46`, and `runs.go:124` and `:128`. Held.
  - The `PATTERN-cli-cobra` viewcli bullet gains reportcli and reportengine. Held.
- **Card 13, cost-run-panels**: comes After 12, and reaches card 11's fields through card 12. Held.
- **Card 14, spec-and-study**: the research index rule (`cmd/lym/researchpreamble_test.go:37`) says an acted-on study's outcome opens with no status word, which the card states. Held.

**Findings**

- **F1 — MEDIUM, consistency.** Location: `internal/boardcli/serveopen.go` (file header), cards 6 and 8.
  - Card 6 adds `lym board serve` to `removedVerbs`. That guard scans every production `.go` file (`cmd/lym/removedverbs_test.go:15-24`, `:70-80`).
  - The header comment at `internal/boardcli/serveopen.go:1` still reads "serveopen.go holds the operator verbs `lym board serve` and `lym board open`".
  - Card 6 targets only member glyphs in that file. Card 8 changes only the file name at the head of the comment. No card rewrites the verb's name there.
  - The guard is `//lym:only darn-guards parent-align finalize` (`removedverbs_test.go:40-41`), so the card gate passes, and the failure first shows at finalize.
  - Fix: add the file-header rewrite to card 6. Either list `internal/boardcli/serveopen.go`'s header in its Intent, or widen card 8's Intent from "only the file name" to the header text naming `lym board open` alone.

- **F2 — LOW, consistency.** Location: `pattern/PATTERN-cli-cobra.md`, "Package naming", cards 2 and 6.
  - After cards 2 and 6, `boardcli` imports `hubboard` and `viewcli`, which is a cli importing a cli. The section's rule is "`&lt;module&gt;cli` imports `&lt;module&gt;engine`", and it lists deviations such as `shedcli` using `loomcli`. No card adds a `boardcli` bullet.
  - boardcli already imports other non-engine packages with no bullet, so the list does not claim to be complete for boardcli. That is why this is LOW.
  - Fix: card 6 adds a `boardcli` deviation line naming `viewcli` and `hubboard`, or no change.

No throwaway repositories were created.

Tool calls:
1. grep for reflect in the hubview, viewcli, boardengine and reportengine tests, plus the head of reportengine's `seam_enforcement_test.go`: the manifest had no seam-test reading.
2. grep for `//lym:guard` users, PATTERN `(test)` tests, and the file-length rules: I needed whether the ratchet requires an exact entry.
3. grep of `internal/pattern/check.go` and `researchpreamble_test.go` for the entry and index rules: card 9's and card 14's invariants were not in the manifest.
4. grep of `PATTERN.md`, `pattern/*.md` and every `internal/*/doc.go` for text about board-server, viewer, cost and hubboard behaviour: this finds doc text that cards make false.
5. `hubview/doc.go` and `viewcli/doc.go` whole, the `WriteLauncher` and opener callers, and the background lines: needed to check doc text and the callers card 5 changes.
6. The stand-ins and isolation background lines, and boardengine `doc.go` mentions of the viewer or server: needed to verify card 9's claim and card 6's doc coverage.
