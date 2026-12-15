## Goal

Hub view Board and Cost layouts, retiring the board server

Takes: The Runs layout's markdown renderer, hub-view-actions' action hold that D12's board writes join, and the frame's panel interface. D12 whole: the Board layout as one panel laid out as the board README with B1 to B5, its writes in process through the board's exported methods (Board.Expecting, UpsertTaskReporting, MoveInQueue; park, unpark and priority through the upsert under checkParkChanges), the revision check under the write lock and the 409 answer showing the fresh entry beside the edit, the write handling and checks of internal/boardserve moved into hubview rather than rewritten, lym board open opening the hub's Board layout, internal/boardserve, lym board serve and board.html's served mode removed with runproc's RoleBoardServer kept for an older binary's record, board.html's file mode kept. D14's Cost steps: C1, C2, C3, C5 and C6 read through internal/reportengine, which gains the aggregate of cost by day and model with unknown-cost sessions apart, charts as SVG drawn in Go with a title on each mark. PATTERN-hub-view's entry in PATTERN.md and its tier0 scan, landing with the board server's removal as the record says. D18 whole: docs/hub-view.md completed, docs/design/gui/spec.md, docs/overview.md dropping internal/boardserve, the research study's preamble and index entry.
Delivers: The Board and Cost layouts in the view template; every board write the board server had plus queue move, park, unpark and priority; the board server, its verb and served mode gone; the reportengine daily aggregate; PATTERN-hub-view with its scan; the docs of the whole split.
Exports: reportengine's cost by day and model: called by hubview's cost-daily panel in this part. hubview's board write handler: called by the Board panel's forms in this part. hubview's Board layout URL: opened by boardcli's lym board open in this part.

## Scope

The part changes these packages:

- internal/hubview (about 2800 changed lines)
- internal/boardcli (about 150 changed lines)
- internal/boardengine (about 60 changed lines)
- internal/reportengine (about 250 changed lines)
- internal/runproc (about 5 changed lines)
- internal/viewconfig (about 30 changed lines)
- docs (about 250 changed lines)
- . (about 3 changed lines)

## Decisions

### D12 — Board layout replaces the board server

The Board layout is one panel laid out as the board README, B1 to B5 as the spec draws them.
Its writes go in process through the board's own exported methods, as the board server's writes do now,
with the entry revision check under the write lock and a 409 answer showing the fresh entry beside the operator's edit;
the write kinds grow by queue move, park, unpark and priority.
`lym board open` opens the hub view at the hub's Board layout.
`internal/boardserve`, `lym board serve` and `board.html`'s served mode are removed;
`runproc` keeps recognising the board server's role, so a record an older binary's board server left is still ended and pruned.
`board.html` keeps its file mode, rendered by `internal/boardengine/render.go`.

Rationale: the view carries every write the board server has, so one server writes the board.

### D14 — Runs and Cost layouts

The Runs layout carries R1 to R5 and R8 as the spec draws them, the selected run a URL parameter.
R5 renders a run's tracked `_lym/` records through D13's renderer.
R8's actions run through D9.
The Cost layout carries C1, C2, C3, C5 and C6, read through `internal/reportengine`;
C3 adds an aggregate there of cost by day and model, which `lym report cost` lacks.
Charts are SVG drawn in Go, each mark with a `<title>` tooltip.

### D18 — Docs

A new `docs/hub-view.md` (new) describes the verbs, the trust boundary and its bound, the URL shape, the `view` module and the panels.
`docs/design/gui/spec.md` takes the hub in its URLs, the two new panels with their smallest sizes,
and the farm switch writing `gate.farm.enabled` with the placement picker writing `beam.gate_host`.
`docs/overview.md` lists the new packages and drops `internal/boardserve`.
The research study `docs/research/gui-contents-research.md` and its index entry record that this task acted on it.

### Added after Discussion (parent, 2026-12-15): Shorten two PATTERN entries to make room for PATTERN-hub-view

Decision: PATTERN-test-stand-ins drops '; a rebuilt one stays marked; no note asks to re-record it', and PATTERN-test-isolation names lymbin without its two function names; both details already stand in their background files.

Rationale: PATTERN.md's headroom refuses the record's fixed PATTERN-hub-view line by 99 bytes; these cuts free 102 bytes and lose no rule.

### Added after Discussion (parent, 2026-12-15): PATTERN-test-isolation names lymbin alone

Decision: PATTERN-test-isolation's text becomes the line below; StartFarm and StartUnprivilegedFarm stay named in its background file.

Rationale: Second half of the 102 bytes the headroom needs.

### Added after Discussion (parent, 2026-12-15): internal/viewcli joins the run's packages

Decision: The run also changes internal/viewcli, to carry the board and the cost reader to hubview in the Hub value it builds.

Rationale: The Board and Cost layouts cannot reach their data otherwise; the change stays inside the record's delivered layouts.

### Added after Discussion (parent, 2026-12-15): internal/hubboard holds a hub's board-config wiring

Decision: The run may add the package internal/hubboard as the home of a hub's board-config wiring, used by both boardcli and viewcli; cards 2, 3 and 6 stand as written.

Rationale: boardcli imports viewcli for lym board open, so the wiring both need cannot live in either without an import cycle; a small shared package is the narrowest home.

### Added after Discussion (parent, 2026-12-15): Card 6's gate drops the package it deletes

Decision: Card 6's verify failure './internal/boardserve: directory not found' is the card's own removal of that package and is no fault: drop ./internal/boardserve from the card's gate package list, or take the plan-level verify as the card's proof. Every other tier of the card's gate passed (report 06-retire-board-server-a1, head af739aa1b).

Rationale: No source change can clear a test call on a package the card is meant to delete; the remaining packages' tiers, vet and guard passed.

### Added after Discussion (arbiter, 2026-12-15): Card 6 (06-retire-board-server) names the moved test as a Delete and a Create

Decision: In card 6, 06-retire-board-server, replace the **Move:** group, whose one entry is internal/boardserve/owneronly_windows_test.go, with that path added to the card's **Delete:** list and a new **Create:** group holding internal/hubview/owneronly_windows_test.go. The card's prose (git mv carries the file to internal/hubview with its package clause changed) and every other group stay as written. The code needs no change: commits 68943b6b9 and af739aa1b already hold the move, and the card's gate then runs without ./internal/boardserve.

Rationale: The card gate takes a card's packages from its target directories and drops a directory only when every target in it is a Delete (planparser.CardPackages). A Move entry counts as a non-Delete target in its old directory, so internal/boardserve stayed in the gate's package list after the card deleted it, and the earlier decision to drop it could not be carried out by the implementer, which does not set the gate's package list. Naming the move as a Delete of the old path and a Create of the new one makes internal/boardserve delete-only, so the gate drops it and tests internal/hubview, where the file now lives.

### Added after Discussion (arbiter, 2026-12-15): PATTERN-file-length drops its ratchet bookkeeping detail to make room after the parent merge

Decision: PATTERN-file-length's overview line in PATTERN.md drops ', its entry lowered as it does, and leaves the list at the cap' and becomes the text below; pattern/PATTERN-file-length.md stays as it is. This is one of four cuts (PATTERN-file-length, PATTERN-test-only-code, PATTERN-test-speed, PATTERN-research-preamble) that together free 173 bytes, taking the merged PATTERN.md from 15731 to 15558 bytes, under the 15564-byte headroom line. Parent-Align makes all four in the merged tree and checks them with lym loom lint-pattern --base <merge base>.

Rationale: The parent's PATTERN-lym-release entry and longer PATTERN-strand-broker put the merged PATTERN.md 167 bytes past the headroom line, which the verify gate lints from the merge base. The dropped clause already stands in the background file's Rule section (a shrinking listed file lowers its entry; a file at the cap leaves the list), so no rule is lost. With the four cuts the task's net growth of PATTERN.md against its parent is below zero, so a later parent at or under the line stays under it after a merge.

### Added after Discussion (arbiter, 2026-12-15): PATTERN-test-only-code drops its list of test-support packages

Decision: PATTERN-test-only-code's overview line in PATTERN.md drops ' (`internal/testkit`, `gitkit`, `hubforge`)' and becomes the text below; pattern/PATTERN-test-only-code.md stays as it is. Second of the four cuts the PATTERN-file-length decision of this date names.

Rationale: The background file's Rule section names the test-support packages (internal/testkit with its kits, internal/gitkit and internal/hubforge), so the overview loses no rule; the cut frees 43 of the 167 bytes the headroom line needs.

### Added after Discussion (arbiter, 2026-12-15): PATTERN-test-speed drops its pointer to the markers

Decision: PATTERN-test-speed's overview line in PATTERN.md drops '; markers per the background' and becomes the text below; pattern/PATTERN-test-speed.md stays as it is. Third of the four cuts the PATTERN-file-length decision of this date names.

Rationale: The clause only points at the background file, whose marker rules stand there unchanged and which the entry links anyway; the cut frees 28 bytes.

### Added after Discussion (arbiter, 2026-12-15): PATTERN-research-preamble drops its list of preamble fields

Decision: PATTERN-research-preamble's overview line in PATTERN.md drops ' of date, commit, by, status and outcome' and becomes the text below; pattern/PATTERN-research-preamble.md stays as it is. Fourth of the four cuts the PATTERN-file-length decision of this date names.

Rationale: The background file's Rule section lists the preamble's fields (date, commit, by, status and outcome, and no other), so the overview loses no rule; the cut frees 40 bytes, bringing the four cuts to 173.

## Constraints

- PATTERN-cwd-resolution, PATTERN-sole-parsers, PATTERN-owner-machine and PATTERN-github-auth bind D3 and D11 as those decisions say.
- PATTERN-lym-files: the server's machine-wide files live under the per-user lym state directory in a directory `internal/lymdirs` names, locks through `lock`.
- PATTERN-config-key-names: a key named in a message, such as `view.layouts`, is rendered by `configengine`'s key-name helper.
- PATTERN-fabric-boundary: reading another machine's pushed records runs git only inside `internal/fabricengine`.
- PATTERN-file-length: each production Go file stays under 1000 lines.
- PATTERN-test-speed, PATTERN-test-isolation, PATTERN-test-stand-ins: tests run through `lym gate test` at the lowest tier that fits, hub fixtures through `hubforge`, no stand-in for a repository module's records.
- Facts the design rests on:
  `internal/boardengine/render.go` writes `board.html` with `board-data.js`, so the file mode outlives the server;
  the farm listener state record mirrors the farm's last queue report, whose holders carry `expected_seconds`, and counts its active runs without listing them;
  the throttle state is machine-wide per farm machine.
- goldmark's HTML renderer omits raw HTML unless built with its unsafe option (goldmark v1 README, renderer options).
- htmx 2 reads its config from a `<meta name="htmx-config">` tag, which carries `includeIndicatorStyles` and `allowEval` (htmx 2 reference, configuration).
- htmx 2's default `responseHandling` swaps a 2xx answer but a 204, and swaps no 4xx or 5xx answer, which it treats as an error
  (htmx 2 reference, configuration, `htmx.config.responseHandling`); hence D2's meta tag.
- A `SameSite=Strict` cookie is withheld from a cross-site request, and a navigation a `file://` page starts, redirects included, has an opaque, cross-site initiator
  (RFC 6265bis, Same-site and Cross-site Requests); no browser was observed, so D2's `/auth` does not rely on a redirect carrying the cookie.
- configengine admits `shuttle.tenting`, a confinement key, only in the hub's default layer (`internal/configengine/layers.go`),
  so D10's tenting switch shows `on` and `off` until note `tenting-na-without-landlock` adds the `n/a` state.
- A CSP without `'unsafe-inline'` in `style-src` blocks `style` attributes as well as `<style>` elements (CSP Level 3, `style-src`), hence D2's stylesheet route and SVG attributes.

## Auto-mode assumptions

- D1, D4, D6's 24-hour window, D7, D8's farm switch on `gate.farm.enabled`, D9, D12 and the five-second refresh of D4 are self-picked; the support log's question ledger gives each reason.

## Open risks

## Acceptance criteria

- D12: a tier1 test applies each board write kind through the Board panel, including queue move, park and priority, and sees a stale-revision write answer the fresh entry.
- D12: a tier1 test shows `lym board open` opening the hub view's Board layout;
  a tier0 test shows `lym board serve` no longer exists and the registration check passes without it.
- D14: a tier0 test of the new aggregate in `internal/reportengine` shows cost by day and model from session records, with unknown-cost sessions counted apart.
- PATTERN-hub-view: a tier0 test scans the production packages and finds none but `internal/hubview` (new) that starts an HTTP server,
  through `http.Server`, `http.Serve` or `http.ListenAndServe`; it lands in part 3 of D16, with the board server's removal.
- D18: Review: `docs/hub-view.md` (new) describes the verbs, the trust boundary with D2's bound, the URL shape, `view.layouts` and each panel;
  `docs/design/gui/spec.md` shows `/h/<shortname>/l/<layout>`, the `hubs` and `gate-runs` panels in its size table, and the farm switch writing `gate.farm.enabled`;
  `docs/overview.md` lists `internal/hubview` (new) and `internal/viewcli` (new) and no longer `internal/boardserve`;
  `docs/research/gui-contents-research.md`'s preamble and index entry name this task as acting on the study.

## PATTERN changes

- `PATTERN-hub-view` — adds: Serving a browser page: only `lym view`'s one machine-wide loopback server, cookie token, own-origin CSP; its actions run lym verbs as children from its action table, board writes in process. (test)
- `PATTERN-test-stand-ins` — changes: A stand-in: never for a repository module's state, records, config or output; drive that module or move the test there. Outside: below the one module reaching it, one per boundary, only recordings, held by a contract test. — added after Discussion (parent, 2026-12-15)
- `PATTERN-test-isolation` — changes: Testing package: hermetic git and `tmuxkit.Main`; shared support in one `internal/testkit/<kit>/`; a read-only or unreadable directory via `permkit.Chmod`; hub fixtures via `hubforge`; a farm server started only through `lymbin`. (test) — added after Discussion (parent, 2026-12-15)
- `PATTERN-file-length` — changes: Writing a production Go file under `internal/` or `cmd/`: at most 1000 lines; a file the ratchet lists may only shrink. (test) — added after Discussion (arbiter, 2026-12-15)
- `PATTERN-test-only-code` — changes: Writing a function only tests call: it lives in a `_test.go` file or a test-support package, never a production file; every other function is reachable from a `main` package. (test) — added after Discussion (arbiter, 2026-12-15)
- `PATTERN-test-speed` — changes: Writing or running a test: via `lym gate test` by key; one `tiergate.Require` tier, lowest that fits; few broad tests, none redundant, a case's own only if it broke before or is critical; a package within the gate's time budget. (test) — added after Discussion (arbiter, 2026-12-15)
- `PATTERN-research-preamble` — changes: Writing or acting on a study under `docs/research/`: each listed report opens with the index's yaml preamble; a change that acts on, declines or replaces a study updates its preamble and index entry with it. (test) — added after Discussion (arbiter, 2026-12-15)
