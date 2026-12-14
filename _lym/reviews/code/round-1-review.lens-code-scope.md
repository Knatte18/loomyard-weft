```yaml
lens: code-scope
outcome: reported
```

**Task:** code-scope lens. I traced each change in the diff to the record's decisions and each decision back to the changes that build it. The record has no `Added after Discussion` entries.

**Per change**

| Change (plan card) | Traces to |
|---|---|
| `PrimeOfHub` moved into `hubgeom`, the three `machinecli` callers, `hubgeom/doc.go` (1) | D3 |
| `internal/viewconfig`, its `configreg` entry and test (2) | D4 |
| Strictness test set, `PATTERN-config-layers.md`, `viewconfig` line in the overview (2) | forced by the new module |
| `hubview` `Hub`, panel interface, hubs panel and filter, layout validation, stylesheet (3) | D3, D4; the stylesheet also D2 |
| Handler, checks, headers, `/auth`, templates, vendored htmx, `view.css`, `auth.js` (4) | D2 |
| URL routes, frame, picker, two-hubs refusal (4) | D4 |
| `view.js` gone line (4) | D1 |
| `run.go`, `state.go`, owner-only files, `lymdirs.HubViewDirName` (5) | D1 |
| Unbounded-wait list, `PATTERN-daemon-wakeups.md`, `PATTERN-lym-files.md`, `lymdirs/doc.go` (5) | forced by D1 |
| `viewcli/hubs.go` and its test (6) | D3 |
| `lym view open` and `serve`, openers, run-agent refusal, spawn, hidden flags (7) | D1 (the flags serve D1's tier1 idle-exit criterion) |
| `main.go` mount, sandbox exclusion, `PATTERN-cli-cobra.md` (7) | forced by D1 |
| `docs/hub-view.md`, overview `viewcli`, `hubview` and Modules lines (7, 3) | board entry's Takes and Delivers |
| `docs/design/gui/spec.md` URL scheme and `hubs` panel size (7) | forced by D4 |
| Research preamble and index outcome (7) | forced by PATTERN-research-preamble |
| Glossary line (8) | D17 |
| Format commit | forced by the gate |

No change is unrequested scope.

**Per decision**

| Decision | Built by |
|---|---|
| D1 (less the action holds) | cards 4 (`view.js`), 5 and 7. One clause differs slightly, see the finding below. |
| D2 | cards 3 (stylesheet) and 4 |
| D3 (less other machines' runs and the later parts' fact reads) | cards 1, 3, 4 (`POST /hubs`), 6 and 7 (the hand) |
| D4 | cards 2, 3, 4 and 7 |
| D17 | card 8; the line matches the record word for word |

No decision is left unbuilt.

**Findings**

1. **NIT, design**, `internal/hubview/server.go:120-126`: a valid `/auth` request does not stamp the last-request time.
   - D1 says the server exits once it sees "no request carrying the token within the idle bound" (`decision-record.md`, D1).
   - `/auth` carries the token in its query, but `ServeHTTP` stamps only on the cookie branch, which skips `authRoute`.
   - Card 4 words the stamp as "passes the cookie check", so the code follows the plan.
   - The practical effect is negligible: `open`'s `POST /hubs` stamps just before the browser asks for `/auth`.

**Tool calls:** none.
