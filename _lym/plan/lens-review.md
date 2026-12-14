# Lens review

Every lens fork returned a report: coverage, row-validity, forced-edits, guard-reach and way-forward.
Duplicate findings across lenses are merged and listed once, under the lenses that raised them.

- coverage, row-validity, guard-reach, way-forward — BLOCKING/MEDIUM — failed re-exec leaves a server with no listener or lock — fixed as proposed: card 5's `failed` logs the error and ends `Run`, a `TestRun` row drives `beforeExec` then `failed` and asserts the error and a free lock, and the overview's reexec-identity decision says so.
- coverage — MEDIUM — `open`, `handHub` and the launcher's owner-only mode untested — fixed differently: no tier0 `runOpen` test with fakes; the card 7 tier1 test runs `lym view open` from a hubforge hub against the running server, asserting the handed path in the state file and the launcher's mode 0600, and card 5's `TestRun` asserts `WriteLauncher`'s mode and exact target. The spawn path stays untested, since it guards no record.
- coverage, row-validity — BLOCKING/MEDIUM — `TestListHubs` fixture: every hubforge hub reads `tst` (`internal/hubforge/hub.go:80-82`), and the fourth hub was no readable hub — fixed as proposed: card 6 writes distinct shortnames `one`, `two`, `three` and a no-prime `bad` directory, makes the fourth a hubforge hub rewritten to `one`, and asserts each 409 names exactly two paths.
- coverage — LOW — layout named `now` where D4 and the spec name `Now` — fixed as proposed: the template ships `Now`, and card 3's `layoutSegment` lower-cases the name into the URL segment.
- coverage — LOW — no card builds D4's filters through `hx-push-url` — fixed as proposed: card 3 gives the hubs panel an all/unreadable filter whose links carry `hx-push-url`, with a test subtest.
- coverage — LOW — `#gone` mark and `view.js` tag unasserted — fixed as proposed: a `TestServer` row on the layout page.
- coverage — LOW — `GET /` redirect untested — fixed as proposed: a `TestServer` row, skipping a hub with a cause.
- coverage — LOW — `ReexecEnv` bound unstated — fixed as proposed: card 5 states it lets through only a token the same-user process already reads in the owner-only state file.
- row-validity — MEDIUM — `TestRun` re-exec row sets the process environment — fixed as proposed: card 5 adds an `Options.Setenv` seam, nil being `os.Setenv`, which the test records, so the subtests stay parallel.
- row-validity — MEDIUM — tier1 serve test does not say where the state file is — fixed as proposed: card 7 reads `hubview.Paths(filepath.Join(<LYM_STATE_HOME>, "lym"))` and names the working directories.
- row-validity — LOW — Origin rows could pass on the cookie's 401 — fixed as proposed: they carry the valid cookie and assert exactly 403.
- row-validity — LOW — card 4's 409 row repeats card 6's — fixed as proposed: the card 4 row is dropped and the card says where the 409 is asserted.
- row-validity — LOW — stylesheet row inside the validation table — fixed as proposed: its own subtest.
- row-validity — LOW — hand-built `ConfigDirs` field unstated — fixed as proposed: cards 3 and 4 set `Board` to a temporary directory with no `_lym/config/view.yaml`.
- guard-reach — MEDIUM — the hub-less entry for an unreadable machine record reaches `/` and the picker — fixed as proposed: card 6 places it last with no shortname, and card 4's `/` and picker skip a hub with no shortname or a cause.
- way-forward — MEDIUM — a hub with a `Cause` has no page behaviour — fixed as proposed: card 4 answers its pages 422 showing the cause and way forward, and `/` skips it.
- guard-reach — LOW — `Dev` and `DevPorts` branches name no reaching input — fixed as proposed: card 5 names a state file D15's dev-mode server leaves.
- guard-reach — LOW — cookie on static routes during `/auth` unexplained — fixed as proposed: card 4 states the same-site subresource request carries the `Strict` cookie.
- way-forward — MEDIUM — `open`'s timeout and spawn failure name no next step — fixed as proposed: card 7 names the server log, the pid and `lym view open` again.
- way-forward — LOW — 401, 404, 421 and 403 name no next step — fixed as proposed: card 4 names `lym view open`, `/`, the hub's first layout, the server's address and the own-page rule.
- way-forward — LOW — an unreadable `view.yaml` names no way forward, and one bad layout refused all — fixed as proposed: card 4's 422 names `view.layouts` and `lym config view`, and card 3's `validateLayout` checks one layout so the others render.
- way-forward — LOW — no-shortname refusal names no next step — fixed as proposed: card 6 names `lym fabric shortname <name>`, which `lym fabric --help` lists as recording the hub's shortname.
- way-forward — LOW — `PrimeOfHub`'s error carries no way forward — fixed differently: the proposal to change the error in place would change `machinecli`'s messages beyond the move card 1 is; card 6's `listHubs` and `checkHandedHub` append the way forward where the hub view shows the cause.
- way-forward — LOW — opener failure names no way forward — fixed as proposed: card 7 names the launcher to open by hand.
- way-forward — other — one fixed cookie name collides across ports — fixed as proposed: card 4's `CookieName(port)` gives `lym_view_<port>`, and card 7's `handHub` uses it.
- forced-edits — LOW — no PATTERN-lym-files bullet for the new state directory — fixed as proposed: card 5 extends `pattern/PATTERN-lym-files.md`.
- forced-edits — LOW — hubgeom `doc.go` under `Extends` though its I/O line goes false — fixed as proposed: card 1 lists it under `Edit` and narrows the line. Its claim that hubgeom imports `fabriclayout` holds: `internal/hubgeom/dobbygeom.go:14`.
- forced-edits — LOW — the cli-cobra deviation line names only `hubview` — fixed as proposed: card 7's line names every package `viewcli` calls.
- forced-edits — LOW — `boardserve#Run` in `Uses` is the wrong model — fixed differently: card 4 uses `internal/boardserve#Server.ServeHTTP`; card 5 names the files `owneronly_other.go` and `owneronly_windows.go`, since `internal/boardserve#hardenFile` resolves ambiguous in `lym quarry resolve`.
- forced-edits — LOW — owner-only helper undeclared — fixed as proposed: card 5 declares `plan:internal/hubview#hardenFile`.
- forced-edits — LOW — `docs/design/gui/spec.md` goes stale — fixed as proposed: card 7 edits its URLs and Panel sizes table.
- forced-edits — LOW — the study's preamble and index entry not updated — fixed as proposed: card 7 sets `docs/research/gui-contents-research.md` to `acted-on` and updates `docs/research/README.md`, per PATTERN-research-preamble.
- forced-edits — LOW — "board viewer" becomes a Never word that `internal/boardcli/serveopen.go:50` uses — disputed, premise false: the glossary's lines give the words never to use for the term (`internal/heddleengine/glossary.md:3`), so the word is ruled out for the hub view only, and `serveopen.go:50` names the board's own page; D17 gives the line verbatim.
- forced-edits — LOW — no `TestRunCommand_MarksOnlyARunsOwnVerbs` row for the view verbs — disputed, premise false: the root marks a command as a run's own process only when it carries the run-process annotation (`cmd/lym/main.go:206-208`), so an unmarked verb cannot be held by a pause; card 7 states the verbs carry none.
