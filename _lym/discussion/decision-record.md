# Decision record: hub-view

## Goal

Build the interactive hub view that `docs/design/gui/spec.md` and its SVG sketches draw:
one browser view, served by lym's own server, holding every hub on this machine, its panels refreshing themselves live.
The entry's three wishes are panels of that view:
every hub with its running runs, its halts and what waits for the operator;
the gate tier runs in flight and just ended, with worktree, tier, host, result and how far each has come;
and the farm state reed's status bar shows, with a throttle toggle that runs the same verb as `lym gate farm throttle`.
The hub view replaces the board viewer's server.

## Scope

In:

- One machine-wide server under a new verb subtree, `lym view`, with the frame the spec draws:
  header, named layouts of 12-column tiles, panels that each refresh on their own route, dark theme, filters in the URL, development mode.
- The four layouts the sketches draw, Now, Runs, Board and Cost, with every panel in the spec's panel-size table,
  plus two panels the entry asks for: `hubs` and `gate-runs`.
- The spec's actions: settling halts, answering parent asks, `pr-continue`, run actions, board writes, the autonomy, tenting, farm and throttle switches.
- Retiring `internal/boardserve` and `lym board serve`; `lym board open` opens the hub view's Board layout.
- A new hub-wide `lym config` module `view` holding the layouts.
- Docs: a new `docs/hub-view.md` (new), `docs/overview.md`, the spec, and the research study's preamble.

Out:

- Hubs on other machines, as through Slack (operator, 2026-12-14).
  A run another machine owns shows its pushed records only, as the spec says.
- Research items the sketches do not draw: R6, R7, R9, B6, B7, M1, M2 beyond the header's beam list link, T2, T3, G3, G4, S1, S2, E1 to E3, X1, X2, C4, C7.
- The gate-runs rows for tier runs other machines send to this machine:
  the entry conditions them on `lym-peer-mesh`, a note with no design yet (see Open risks).
- Removing the static `board.html` and `board-data.js` files the board render writes: they stay a file-only view.

## Decisions

### D1 — One machine-wide server, `lym view`

The hub view is one server per machine and user, under a new cobra subtree `lym view` mounted in `cmd/lym/main.go`:
`lym view open` makes sure the server runs, hands it the path of the hub it was run from, and opens the browser at that hub's first layout;
`lym view serve` is the detached server, started by `open` and run by hand only to watch it.
The engine is a new package `internal/hubview` (new), the CLI `internal/viewcli` (new).
The server keeps a single-instance lock and an owner-only state file holding pid, port, token and the hub paths `open` handed it,
in a new directory under the per-user lym state directory that `internal/lymdirs` names.
It binds `127.0.0.1`, on the port its state file names when that port is free, otherwise on a free one.
It is no run's process and no hub's, so it registers in no hub's `runproc` directory; its state file is its record.
When its binary is replaced it re-execs onto the new one, as the dobby does through `internal/selfexec`,
and the new process keeps the state file's port and token, so open pages go on refreshing.
It exits once no request carrying the token came within the idle bound.
Its watch loop for both checks follows PATTERN-daemon-wakeups and is listed with the other unbounded waits.
A small served script marks the page with a line naming `lym view open` once its refreshes fail, so a page whose server ended says so.
Both verbs refuse a run agent's session, as `lym board serve` does.
Its spawn is logged through `internal/logger` and its binary named by `selfexec.LymBinary`, per PATTERN-child-processes.

Rationale: one tab and one bookmark show every hub.
The board server's lifecycle is proven; re-exec with a kept port and token keeps a live page live across a deploy.

### D2 — Trust boundary: loopback, token cookie, own-origin CSP

The launcher page `lym view open` writes beside the state file sends the browser to `/auth` with the token and the hub;
the server answers with an `HttpOnly`, `SameSite=Strict` cookie holding the token and redirects to that hub's layout.
Every request needs the cookie, compared in constant time, and the Host `127.0.0.1:<port>`;
every POST needs an Origin equal to the server's own.
Every response carries `Cache-Control: no-store`, `X-Content-Type-Options: nosniff` and no CORS header.
The Content-Security-Policy admits scripts and styles from the server's own origin only, with no inline script, no inline style and no `eval`.
So no element carries a `style` attribute:
tile placement comes from a stylesheet the server generates per layout on its own route, one class per tile;
bars and charts are SVG drawn with presentation attributes such as `width` and `fill`, never a `<style>` element.
htmx 2 is vendored as one file under `internal/hubview` (new) and served from the server's origin;
the page sets `includeIndicatorStyles` and `allowEval` to false through its `htmx-config` meta tag and uses no `hx-on` attribute.
The few scripts the spec allows where htmx falls short are plain files served the same way, with no Node build step.

Bound: browsers send a cookie for `127.0.0.1` to every port of that host,
so a process of the same user that reads the owner-only state file, and a loopback listener the operator's browser visits, can act as the operator.
A web page of another site cannot, since the cookie is `SameSite=Strict` and every write needs the server's own Origin.

Rationale: a server-rendered page cannot carry the token in script, and the cookie keeps every htmx request authenticated with no token code.

### D3 — Reading every hub on the machine

Each request takes the hubs from the machine record of hubs, `internal/hubregistry`, and from the hub paths `open` handed the server,
each checked against its hub's Bolt shortname record; a path whose check fails is dropped.
The server takes each hub's absolute path and builds the hub's geometry through `hubgeom`;
the engine never imports `lymcwd`, and only `lym view open` resolves the cwd's hub.
Each fact is read through the package that owns its format:
run state through `runfsm`, halt settlers through `stopclass`, the board through `boardengine`, slot holders, queue tickets and tier-run records through `gateslot`,
the farm listener's state record through `farmlisten`, account windows through the account store's package.
A hub or record that cannot be read shows a one-line cause in the panels that need it, and every other hub and panel renders.
A run another machine owns shows its pushed records only, read through `internal/fabricengine`, with the age of its last push;
its actions are disabled with a tooltip naming the owner machine, per PATTERN-owner-machine.

Rationale: the machine record is the one machine-wide list of hubs; the handed paths cover a hub whose creel daemon never ran here, as `lym board open` does today.

### D4 — URLs, layouts and the `view` config module

Every page belongs to one hub: `/h/<shortname>/l/<layout>`.
`/` redirects to the first live hub; `lym view open` lands on its own hub through `/auth`.
The header shows one tab per layout of that hub and a hub picker of every live hub.
The layouts live in a new hub-wide `lym config` module `view`, key `view.layouts`, in the shape the spec sketches;
its template ships the layouts whose panels exist, so a hub with no `_lym/config/view.yaml` gets them.
The layouts are read and validated on each request:
an unknown panel, a tile outside the 12 columns, or a tile smaller than its panel's smallest size refuses the layout,
and the page shows the refusal naming the layout, the tile, the panel, the size it needs and the key `view.layouts`.
A panel is one Go template and one handler, handed its tile's size, refreshing itself with `hx-get` on its own route every five seconds, a named constant;
its filter and sort go into the URL with `hx-push-url`.
`hubs` and `gate-runs` list every live hub whatever the page's hub; every other panel shows the page's hub.

Rationale: a hub-wide config module is the one place lym keeps operator-edited settings (PATTERN-config-layers),
and a hub in every URL gives each page one config to read.

### D5 — The `hubs` panel

A new panel, on the Now layout, with one block per live hub:
run counts by `runfsm` state, one line per run in flight with handle, title, current row and state, halted runs in red,
and the count of inbox items the operator settles, linked to that hub's Now layout.
Its smallest tile is 4×2, which keeps one line per hub with its counts and drops the run lines.

Rationale: this is the entry's first wish in one panel.

### D6 — The `gate-runs` panel

A new panel, on the Now layout, listing for every live hub on this machine:

- tier runs waiting for or holding a local slot, from `gateslot`'s queue tickets and its held-lock read of slot holders, the read `lym gate status` uses, so a crashed run's leftover holder file shows nothing;
- tier runs waiting or running on a farm, from the queue report the hub's farm listener state record mirrors, shown only while that listener runs;
  a holder whose worktree is not the hub's is another hub's and is left out, since that hub lists it itself;
  the host is the record's connected farm machine;
- tier runs that ended in the last 24 hours, from the hub's tier-run records, newest first;
  a record of a carried tier or of the build step ran no tier and is left out, and a tier a failed build blocked shows as blocked.

A run that shows both as a local holder and a farm holder of the same worktree and tier shows once, as the farm run.
Each row shows hub, slug or worktree, tier, host, state or outcome, start time, and the progress of D7.
At full size a status and hub filter goes into the URL; its smallest tile is 4×2, which shows only runs in flight.

Rationale: every source already exists per hub; the panel only gathers them across hubs.

### D7 — How far a gate run has come

A running tier run shows its elapsed time against its expected time, as a bar and as `elapsed / expected`.
The expected time of a farm run is the `expected_seconds` its holder carries in the farm's queue report, `farmwire.QueueHolder`, 0 meaning unknown;
that of a local run is the median of past wall times of the same tier and gate key that `gateslot`'s chooser reads.
A run past its expected time shows a full amber bar with the overrun;
a run with no expected time shows its elapsed time alone.
A waiting run shows its wait since its ticket or request.

Rationale: the expected time exists for every run with a history, in every language, as PATTERN-language-table needs.

### D8 — The farm panel and its switches

The farm panel follows the spec, for the page's hub:
farm up or down from the hub's listener state record, `beam.gate_host`, one row per farm machine with its slots and holders,
the throttle with its end time, and the queue; another hub's holder shows without its name.
The throttle switch runs `lym gate farm throttle on --for <duration>` or `off`, the duration picked beside it.
The farm switch writes `beam.gate_host`: off writes `local`, on writes `auto`;
the placement picker, shown while the farm is on, writes `auto` or `farm-first`.
These writes go through D10's locked setting path.
Each switch redraws from the state its write left, never from the click.
For a hub no farm machine is paired with the panel draws a one-line note.

Rationale: the same verbs as reed's bar keep one writer per setting, and a fixed `auto` gives "on" a placement without a stored one.

### D9 — Actions run lym verbs as child processes

Every action the view offers, but the board writes of D12, runs one `lym` verb as a child process in the worktree it acts on:
the run's worktree for run verbs, the hub's prime for config and farm verbs.
A fixed action table maps each action to its verb and argument shape;
every argument comes from values the server checked against the hub's records,
such as a slug the hub's board holds, a row of the run's recipe, a level of the enum, or a duration within the throttle verb's bound,
and free text, such as a decision or a finding, goes as one argument, never through a shell.
The child runs with an environment from which every lym session variable is dropped, `agentname.StrandNameEnv` among them,
so each verb sees the operator's own unnamed shell, which `lym loom parent-review answer`, `lym loom decision add --by operator` and the settling verbs admit
(the caller checks in `internal/loomcli/parentreview.go` and `internal/loomcli/decisioncmd.go`).
The child is logged, named by `selfexec.LymBinary`, waited on with a bound, and its refusal is shown under the item;
an inbox item leaves only when its source record changes.

Bound: the view can run only the verbs in its table, with the arguments their checks let through, and each verb keeps every refusal it has;
the view itself settles, writes and bypasses nothing.

Rationale: running the verbs keeps every lock, refusal and record they hold, as reed's autonomy buttons already do.

### D10 — Header

The header follows the spec: H1 run counts by state, H2 gate slots with waiters and farm state,
H3 a dot per dobby and orch with the beam count, H4 a bar per Claude account's five-hour and seven-day window,
H5 the count of inbox items the operator settles, and the autonomy and tenting switches.
H1's counts link to the run list filtered to the state once the Runs layout exists, and are plain counts before.
The autonomy switch writes the root's `beam.autonomy` through the autonomy buttons' own locked setter, which `internal/beamcli/autonomytoggle.go` holds today,
moved where reed's verb and the view both call it, so a click on the bar and one in the view are serialised and a click on the level already set writes nothing.
Every setting the view writes carries a `--why` naming the hub view.
The tenting switch writes `shuttle.tenting` with `lym config shuttle --layer default --set` from the hub's prime,
since `shuttle.tenting` is a confinement key and configengine takes it only in the hub's default layer (`internal/configengine/layers.go`);
that layer is hub-wide, so the switch is the hub's tenting.
Both switches redraw from the setting.
The tenting switch shows `on` and `off`.

### D11 — Attention inbox

The inbox follows the spec's A1 to A6 for the page's hub, grouped by kind, oldest first, with the kind filter in the URL:
A1 halts whose `stopclass` verdict, at the autonomy level of the run's own beam, is the operator's, with their settling actions;
A2 halts another settler holds, in muted type, not counted in H5;
A3 parent asks with the answer form; A4 dobby notices; A5 pull requests on the operator's word with `pr-continue`; A6 sessions asking.
A5 reads the pull-request facts from the run's records through `internal/landingshed`, never `internal/pullrequest` (PATTERN-github-auth), and makes no GitHub call on a refresh.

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

### D13 — Markdown rendering

Markdown, rendered by script in `board.html` today, is rendered in Go with goldmark, a new module dependency, which renders no raw HTML unless told to.
R5 and the Board layout share the one renderer.

### D14 — Runs and Cost layouts

The Runs layout carries R1 to R5 and R8 as the spec draws them, the selected run a URL parameter.
R5 renders a run's tracked `_lym/` records through D13's renderer.
R8's actions run through D9.
The Cost layout carries C1, C2, C3, C5 and C6, read through `internal/reportengine`;
C3 adds an aggregate there of cost by day and model, which `lym report cost` lacks.
Charts are SVG drawn in Go, each mark with a `<title>` tooltip.

### D15 — Development mode

`lym view serve --dev <dir>` reads the templates, static files and layouts from that directory on each request instead of the embedded copies,
and the page reloads when any of them changes.
`lym view open --dev <dir>` passes it on.

### D16 — Order of the parts

The view lands in four parts, each usable on its own, each shipping in the `view` template only the layouts whose panels exist:

1. The frame, `lym view`, D1 to D11 and D15: the header and the Now layout with the `hubs`, inbox, farm and `gate-runs` panels, which covers the entry's three wishes.
2. The Runs layout of D14, with D13's renderer.
3. The Board layout of D12, which removes the board server in the same part.
4. The Cost layout of D14.

### D17 — The term hub view

The view is the hub view, added to lym's glossary at `internal/heddleengine/glossary.md` with the line:
**hub view**: lym's browser view of every hub on the machine, served by `lym view`, laid out in panels. Never: dashboard, GUI, board viewer.

### D18 — Docs

A new `docs/hub-view.md` (new) describes the verbs, the trust boundary and its bound, the URL shape, the `view` module and the panels.
`docs/design/gui/spec.md` takes the hub in its URLs, the two new panels with their smallest sizes, and the farm switch writing `auto` when turned on.
`docs/overview.md` lists the new packages and drops `internal/boardserve`.
The research study `docs/research/gui-contents-research.md` and its index entry record that this task acted on it.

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
- A CSP without `'unsafe-inline'` in `style-src` blocks `style` attributes as well as `<style>` elements (CSP Level 3, `style-src`), hence D2's stylesheet route and SVG attributes.

## Auto-mode assumptions

- D1, D4, D6's 24-hour window, D7, D8's `auto` on turning the farm on, D9, D12 and the five-second refresh of D4 are self-picked; the support log's question ledger gives each reason.

## Open risks

- The entry's second wish names tier runs other machines send here once a machine can farm for its peers, through note `lym-peer-mesh`.
  That note has no design yet, and the farm server keeps its holders in memory only, so this record builds no rows for them;
  the parent decides whether the note's work adds them to `gate-runs`, which its idea of a farm machine's window overlaps.
- The header's tenting `n/a` state depends on note `tenting-na-without-landlock`, which adds the kernel check and a tenting switch in reed;
  until it lands the switch shows `on` and `off` only, and that note's switch should write the same default layer D10 writes.

## Acceptance criteria

- D1: a tier1 test starts `lym view serve` against a test state directory, reads its state file, and sees a second serve refused while the first runs, and the first end once its idle bound passes.
- D1: a tier1 test replaces the server's binary and sees the server answer again on the same port with the same token.
- D1: a test shows `lym view serve` and `lym view open` refuse a run agent's session.
- D2: a tier0 test of the handler shows a request without the cookie, with another Host, or a POST with another Origin refused;
  `/auth` with the right token setting an `HttpOnly`, `SameSite=Strict` cookie;
  and every response carrying the CSP with no inline script or style, `no-store` and `nosniff`, and no rendered page holding a `style` attribute.
- D3: a tier1 test with two `hubforge` hubs in a test machine record, one stale entry, and a third hub handed by `open` only, shows the `hubs` panel listing the three live hubs;
  a hub with an unreadable record shows its cause while the others render.
- D3: a test shows a run another machine owns rendered with its actions disabled and the owner machine named.
- D4: a tier0 test shows the shipped template's layouts parse and pass validation, and a layout with a tile below its panel's smallest size, an unknown panel, or a tile past 12 columns refused with a message naming the tile, the panel and `view.layouts`.
- D5: the D3 test's `hubs` panel shows per hub its counts by state, one line per run in flight with halted runs marked, and the inbox count linked to that hub's Now layout.
- D6: a tier1 test with a held slot, a holder file whose lock is free, a queue ticket, a listener state record whose queue report holds this hub's run and another hub's,
  and tier-run records 1 and 30 hours old plus a carried one, shows the held run, the waiting run, this hub's farm run with its host, and the 1-hour run,
  and none of the free holder, the other hub's farm run, the 30-hour run or the carried record.
- D7: a tier0 test of the progress rendering shows a bar at elapsed over expected, a full amber bar with the overrun past it, elapsed alone with no expected time, and the wait for a waiting run.
- D8: a tier1 test clicks the throttle switch and sees `lym gate farm throttle on` write the throttle record and the panel redraw from it; the farm switch off and on writes `local`, then `auto`, to `beam.gate_host`.
- D9: a tier1 test shows an action with an argument that fails its check, such as a slug the board lacks, refused before any child runs;
  a verb's refusal shown under the item while the item stays;
  and a child started from a server whose environment names a strand seeing no `LYM_STRAND_NAME`.
- D10: a tier1 test shows the autonomy switch write `beam.autonomy` with the hub view's `--why` and redraw from the setting,
  and the tenting switch write `shuttle.tenting` into the hub's default layer and redraw from it.
- D11: a tier1 test with a halted run whose verdict is the operator's and one whose verdict is the orch's shows the first in A1 with its settling actions and the second in A2, uncounted in H5.
- D11: `cmd/lym`'s GitHub import guard still passes with the view importing no `internal/pullrequest`.
- D12: a tier1 test applies each board write kind through the Board panel, including queue move, park and priority, and sees a stale-revision write answer the fresh entry.
- D12: `lym board open` opens the hub view's Board layout, `lym board serve` no longer exists, and the registration check passes without it.
- D13: a tier0 test shows markdown with raw HTML rendered with the HTML dropped or escaped.
- D14: a tier1 test shows R2's strip and R3's rows from a run's status history, and R5 rendering a record the run wrote and listing one it has not reached greyed.
- D14: a tier0 test of the new aggregate in `internal/reportengine` shows cost by day and model from session records, with unknown-cost sessions counted apart.
- D15: a tier0 test shows `--dev` serving a template changed on disk on the next request.
- D16: Review: after part 1 alone, the shipped `view` template holds only the Now layout, and it passes D4's validation.
- D17: Review: `internal/heddleengine/glossary.md` carries the hub view line as D17 gives it.
- D18: Review: `docs/hub-view.md` (new) describes the verbs, the trust boundary with D2's bound, the URL shape, `view.layouts` and each panel;
  `docs/design/gui/spec.md` shows `/h/<shortname>/l/<layout>`, the `hubs` and `gate-runs` panels in its size table, and the farm switch writing `auto`;
  `docs/overview.md` lists `internal/hubview` (new) and `internal/viewcli` (new) and no longer `internal/boardserve`;
  `docs/research/gui-contents-research.md`'s preamble and index entry name this task as acting on the study.

## PATTERN changes

- `PATTERN-hub-view` — adds: Serving a browser page: only `lym view`'s one machine-wide loopback server, cookie token, own-origin CSP; its actions run lym verbs as children from its action table, board writes in process. (test)

## Notes for the plan writer

- `internal/boardserve`'s checks and write handling are the model for D2 and D12; move them rather than rewrite them.
