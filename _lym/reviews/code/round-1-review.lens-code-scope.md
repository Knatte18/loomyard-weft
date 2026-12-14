```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: trace each change in the diff to D1, D3, D8, D9, D10, D11, D15 and D16. The record has no `Added after Discussion` entries.

**Changes → decisions**

| Change | Traces to |
|---|---|
| `runproc` `RoleViewAction`, `Remove`, doc, test (card 1) | D9 |
| `gateslot` throttle record reader and doc, `gatecli` callers (card 2) | D8 |
| `gatecli.FarmMachinesOfHub` and its test | D8 (card 9 needs it) |
| `hubgeom.SetAutonomy`, `beamcli` rewire, moved test, `hubgeom` doc (card 3) | D10 |
| `dobbyengine.GateHostOverrides`, test, doc, `PATTERN-config-layers` bullet (card 4) | D8 |
| `dobbyengine/doc.go` joined line | forced (file-length cap) |
| `OriginRecordsPushedAt`, `fabricengine` doc, assertion in `requiredseams` test (card 5) | D3 |
| Anchor wait, help, doc, tests, including the `kill -TERM` fallback in the note (card 6) | D9 |
| Action table, `checkAction`, `childEnv`, runner, end route, inbox forms, `view.js` add-finding (card 7) | D9, D11 |
| `gaterun.ChildMarkerPrefix`, `gateslot.FarmRunEnvNames` | D9 |
| `view.js` holding a panel refresh over a draft, and form reset | forced by the D11 forms inside refreshing panels |
| `lifecycle`, `watchServer`, `stopServer`, kept outcomes, hidden `--action-wait` | D1, D9 (the stop hold also serves D15) |
| Header route, template, seams, autonomy and tenting switches, `viewcli/header.go` (card 8) | D10, D1 |
| `htmx-config` 409/403 entries | D1, D15 |
| Farm panel, template, switches, `viewcli/farm.go`, `viewconfig` template (card 9) | D8, D16 |
| `testkit/sshkit`, `gatecli` `isolatedSSH` using it | forced by card 9's test |
| `cmd/lym/tierpurity_test.go` allowlist entry | forced by card 9's test |
| `ReadPushed`, `pairteardown` doc, owner fields, refusal, `viewcli/runs.go` (card 10) | D3 |
| `dev.go`, `dev.js`, state fields, port split, POST refusal, open switch (card 11) | D15 |
| `PATTERN-daemon-wakeups` bullet | D1, D15 |
| `docs/hub-view.md`, including "header" renamed to "top bar" | forced by the traced changes |

No change is unrequested.

**Decisions → changes**

- **D1:** lifecycle, 409, autonomy pid on the switch, in the 409 and in the waiting note, and the watch loop. `ReapInheritedChildren` was already in `runServe`.
- **D3:** push age, `ReadPushed`, disabled forms with tooltip, refusal.
- **D8:** farm panel, three switches, overrides list, unpaired note.
- **D9:** table, checks, environment, runner, end action, `runproc` role and removal, anchor wait.
- **D10:** header H1–H5, both switches, moved setter. Parts of the spec it points to are missing (finding 1).
- **D11:** A1, A3 and A5 forms.
- **D15:** built, with one gap (finding 2).
- **D16:** the template holds only the Now layout, with the farm tile added.

**Findings**

1. **LOW, scope — `internal/hubview/templates/header.html:13-30` (diff 015, header.html lines 111 and 121-126).**
   - D10 says "The header follows the spec", and two parts of the spec are not built.
   - H2 asks for "one square per gate slot, filled when held" (`docs/design/gui/spec.md:79`). The header shows only the text "gate slots N held, M waiting", with no slot total.
   - H4 asks for the bar to "turn amber past 80 % and red at 100 % or while the account is blocked", with `blocked_until` on hover (`spec.md:89-91`). The bar has no threshold colour and no blocked state, and `AccountWindow` carries no blocked field.
   - Card 8's "What it shows" words H2 and H4 without these, so the gap comes from the plan's wording.

2. **NIT, scope — `internal/hubview/pages.go` (`writePage` of `refusal.html` and `auth.html`), `templates/frame.html`.**
   - D15 says the header "marks every page as dev mode" and "the page reloads when any of them changes".
   - The dev mark is only in the header fragment, and `dev.js` is only in `frame.html`. A dev server's refusal page therefore has neither the mark nor the reload, including the refusal for a broken `view.yaml`.
   - Evidence: diff 015, `frame.html` `DevEvery` block and `header.html` line 106; diff 012, `pages.go` `loadLayouts`.

Tool calls:
1. Grepped `docs/design/gui/spec.md` and read plan cards 6 and 1, which the manifest did not include.
2. Read `spec.md:74-120` (header and inbox items), which the manifest did not include.
