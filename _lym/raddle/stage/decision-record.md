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
- `runproc`'s `view-action` role and record removal, and `lym fabric anchor`'s anchor move waiting on `view-action` children (D9).
- A new hub-wide `lym config` module `view` holding the layouts.
- Docs: a new `docs/hub-view.md` (new), `docs/overview.md`, the spec, and the research study's preamble.

Out:

- Hubs on other machines, as through Slack (operator, 2026-12-14).
  A run another machine owns shows its pushed records only, as the spec says.
- Research items the sketches do not draw: R6, R7, R9, B6, B7, M1, M2 beyond the header's beam list link, T2, T3, G3, G4, S1, S2, E1 to E3, X1, X2, C4, C7.
- The gate-runs rows for tier runs other machines send to this machine:
  the entry conditions them on `lym-peer-mesh`, a note with no design yet, and the farm server keeps its holders in memory only.
- Removing the static `board.html` and `board-data.js` files the board render writes: they stay a file-only view.

## Decisions

### D1 — One machine-wide server, `lym view`

The hub view is one server per machine and user, under a new cobra subtree `lym view` mounted in `cmd/lym/main.go`:
`lym view open` makes sure the server runs, hands it the path of the hub it was run from, and opens the browser at that hub's first layout;
`lym view serve` is the detached server, started by `open` and run by hand only to watch it.
The engine is a new package `internal/hubview` (new), the CLI `internal/viewcli` (new).
The server keeps a single-instance lock and an owner-only state file holding pid, token, the D15 dev directory if any,
the port of a server without dev mode and, apart from it, every port a dev-mode server has bound, and the hub paths `open` handed it, each marked when a dev-mode server took it,
in a new directory under the per-user lym state directory that `internal/lymdirs` names.
It binds `127.0.0.1`, on the port its state file names for its own mode when that port is free, otherwise on a free one;
the exception is D15's: a dev-mode server and a server without dev mode never bind each other's port.
The server itself is no run's process and no hub's, so it registers in no hub's `runproc` directory; its state file is its record.
A fresh serve reads the hub paths of the state file a previous server left and keeps those that pass D3's check,
a serve without `--dev` dropping every path marked as taken in dev mode (D15), and only then replaces the file,
so a hub reached only through `open` stays listed across an idle exit.
When its binary is replaced it re-execs onto the new one, as the dobby does through `internal/selfexec`,
and the new process keeps the port it serves on, the token and the dev directory, so open pages go on refreshing.
It holds the re-exec while any action is in flight:
a D9 child verb still running, whether or not its request still waits on it, the D10 autonomy setter, or a D12 board write.
An action's start and the watch loop's re-exec and idle checks run under one lock of the server, which nothing holds while it waits on an action.
A re-exec check that sees the binary replaced marks the server as closing under that lock, and the server re-execs once no action is in flight.
While closing, it answers every new action but D9's end of a running child 409, naming the restart and that the action can be taken again once the page refreshes;
the dobby's `holdReexec` in `internal/beamcli/dobbydeps.go` checks and then execs with no such lock, so it is the model for the hold only.
A goroutine of the server waits on each child until the child ends (D9), so no child outlives the goroutine that waits on it, and its refusal shows under its item;
the new image still calls `proc.ReapInheritedChildren` before it starts a child, per PATTERN-child-processes.
The lock and the listener close at the exec, since `internal/lock`'s `FileLock` keeps no descriptor open across it:
a serve that takes the lock in that window wins, the re-exec'd process finds the lock held and exits, and the old pages show the `lym view open` mark below.
It exits once, under that lock, the idle check finds no request carrying the token within the idle bound and no action in flight;
a D9 child that hangs holds the exit and the re-exec until D9's end action, the run's `EndSubject` or the hub's teardown ends it.
A hung `lym config` child of the D10 autonomy setter registers in no `runproc` directory and has no end action;
it holds them until it ends, and wherever that hold shows, the child's process id is named for the operator to end:
on the autonomy switch, which shows the write as still running once it outlasts `actionChildWaitBound`,
in the closing server's 409, and in the waiting note of D15's switch.
Its watch loop for both checks follows PATTERN-daemon-wakeups and is listed with the other unbounded waits.
A small served script marks the page with a line naming `lym view open` once its refreshes fail, so a page whose server ended says so.
Both verbs refuse a run agent's session, as `lym board serve` does;
that refusal keeps a run's agent from running the verbs, and guards neither the token, the actions nor D3's `/hubs` route (D2's bound).
Its spawn is logged through `internal/logger` and its binary named by `selfexec.LymBinary`, per PATTERN-child-processes.

Rationale: one tab and one bookmark show every hub.
The board server's lifecycle is proven; re-exec with a kept port and token keeps a live page live across a deploy.

### D2 — Trust boundary: loopback, token cookie, own-origin CSP

The launcher page `lym view open` writes beside the state file sends the browser to `/auth` with the token and the hub in the URL query.
`/auth` answers 200 with an `HttpOnly`, `SameSite=Strict` cookie holding the token and a page on the server's own origin whose served script replaces it with that hub's layout,
since a `Strict` cookie is not sent on a navigation a `file://` page started, through a redirect either (see Constraints).
Every request needs the cookie, compared in constant time, and the Host `127.0.0.1:<port>`;
every POST needs an Origin equal to the server's own.
Every response carries `Cache-Control: no-store`, `X-Content-Type-Options: nosniff` and no CORS header.
Every response carries the Content-Security-Policy
`default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'self'; base-uri 'none'; form-action 'self'; frame-ancestors 'none'`,
which admits scripts and styles from the server's own origin only, with no inline script, no inline style and no `eval`,
and lets no page put the server's pages in a frame.
`frame-ancestors` does not fall back to `default-src`, so the policy names it, as the board server's policy in `internal/boardserve/server.go` does.
So no element carries a `style` attribute:
tile placement comes from a stylesheet the server generates per layout on its own route, one class per tile;
bars and charts are SVG drawn with presentation attributes such as `width` and `fill`, never a `<style>` element.
htmx 2 is vendored as one file under `internal/hubview` (new) and served from the server's origin;
the page's `htmx-config` meta tag sets `includeIndicatorStyles` and `allowEval` to false,
and sets `responseHandling` to swap the 409 and 422 answers of D9 and D12 besides htmx's default swaps (see Constraints);
the page uses no `hx-on` attribute.
The few scripts the spec allows where htmx falls short are plain files served the same way, with no Node build step.

Bound: browsers send a cookie for `127.0.0.1` to every port of that host,
so a process of the same user that reads the owner-only state file, and a loopback listener the operator's browser visits, can act as the operator.
A run's agent outside a tent is such a process: holding the token, it runs every D9 action and D12 board write as the operator's own unnamed shell.
Only tenting keeps a run's agent from the server, since a tented program reaches no loopback address (`docs/tenter-network.md`).
The token also reaches the browser's history through the `/auth` URL, where a same-user process reads it as it reads the state file.
The record accepts this gap and names it under Open risks.
A web page of another site cannot act as the operator, since the cookie is `SameSite=Strict` and every write needs the server's own Origin.

Rationale: a server-rendered page cannot carry the token in script, and the cookie keeps every htmx request authenticated with no token code.

### D3 — Reading every hub on the machine

Each request takes the hubs from the machine record of hubs, through `internal/hubregistry`'s `Live` read, and from the hub paths `open` handed the server.
`lym view open` hands its hub's path with a POST to the server's `/hubs` route carrying the token as its cookie and the server's own Origin,
so only a holder of the token hands a path, which D2's bound says includes a run's agent outside a tent.
The server's CLI layer, `internal/viewcli` (new), resolves each hub's absolute path, recorded or handed, to its prime's location
the way `lym machine start` resolves a machine-record entry:
`primeOfHub` in `internal/machinecli/forget.go` resolves each directory under the hub path, the Bolt checkout excepted, through `lymcwd.ResolveWorktree`,
takes the prime's name from `fabricengine.PrimeName` and builds the prime's location with `lymcwd.NamedWorktree`.
That resolver moves into `internal/hubgeom`, which already imports `lymcwd` and `fabricengine`, where `machinecli` and `viewcli` both call it.
The CLI layer hands the engine the prime's location, from which `hubgeom` reads the hub's geometry;
the engine never imports `lymcwd`.
A handed path passes only when a prime resolves from it so and its Bolt record reads a shortname; one that fails is dropped,
and a path the machine record already holds counts once.
A recorded hub no prime resolves from is listed with the resolver's cause, as below for a hub that cannot be read.
A handed hub whose shortname a recorded hub at another path reads is kept, and D4's rule for two hubs of one shortname applies to it.
A handed path lets through no more than a hub's prime, where D9's child verbs then run as they do for a recorded hub.
Each fact is read through the package that owns its format:
run state through `runfsm`, halt settlers through `stopclass`, the board through `boardengine`, slot holders, queue tickets and tier-run records through `gateslot`,
the farm listener's state record through `farmlisten`,
and account windows through `hubgeom.ReadAccountOverview` on the prime's location, which reads them through `shuttleengines.AccountKeeper` and its `AccountOverview`.
`internal/hubview` (new) never imports `internal/shuttleengine/claudeengine`, per PATTERN-shuttle-provider-seam.
A hub or record that cannot be read shows a one-line cause in the panels that need it, and every other hub and panel renders.
A run another machine owns shows its pushed records only, read through `internal/fabricengine`, with the age of its last push;
its actions are disabled with a tooltip naming the owner machine, per PATTERN-owner-machine.

Rationale: the machine record is the one machine-wide list of hubs; the handed paths cover a hub whose creel daemon never ran here, as `lym board open` does today.

### D4 — URLs, layouts and the `view` config module

Every page belongs to one hub: `/h/<shortname>/l/<layout>`.
`/` redirects to the first live hub; `lym view open` lands on its own hub through `/auth`.
The header shows one tab per layout of that hub and a hub picker of every live hub.
Two live hubs that read one shortname are both listed in the picker with their paths,
and `/h/<shortname>` answers a refusal naming both paths with the way forward `hubregistry`'s `Lookup` gives, removing the extra clone.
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
  `gateslot.Waiter` gains the waiting holder's worktree, which `waiterOf` in `internal/gateslot/pool.go` copies from the `Holder` it already takes,
  and a ticket an older binary wrote reads without it and shows its pid;
- tier runs waiting or running on a farm, from the queue report the hub's farm listener state record mirrors, shown only while that listener runs;
  a holder whose worktree is not the hub's is another hub's and is left out, since that hub lists it itself;
  the host is the record's connected farm machine;
- tier runs that ended in the last 24 hours, from the hub's tier-run records, newest first;
  a record of a carried tier or of the build step ran no tier and is left out, and a tier a failed build blocked shows as blocked.

A run whose wait moves between this machine and the farm can show for a moment both locally and on the farm, until the request it leaves is cancelled.
Rows match on the worktree root each holder's or waiter's worktree lies in, since a local one may name the anchored directory inside it, and on the tier;
such a run shows once, as the farm run.
Each row shows hub, slug or worktree, tier, host, state or outcome, start time, and the progress of D7.
At full size a status and hub filter goes into the URL; its smallest tile is 4×2, which shows only runs in flight.

Rationale: every source but a waiting run's worktree already exists per hub; the queue ticket gains that one field, and the panel gathers the rest across hubs.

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
farm up or down from the hub's listener state record, `gate.farm.enabled`, the prime's `beam.gate_host`, one row per farm machine with its slots and holders,
the throttle with its end time, and the queue; another hub's holder shows without its name.
Each farm machine row's throttle switch runs `lym gate farm throttle on <farm-machine> --for <duration>` or `off <farm-machine>`,
with the row's machine name as `lym gate farm throttle status` lists it and the duration picked beside it.
The farm switch writes the hub's `gate.farm.enabled`, which the gate reads before any placement (`internal/gatecli/farmroute.go`): off writes `false`, on writes `true`.
Off drains the hub's listener: runs already on the farm finish there, then the listener exits and the panel shows the farm down (`internal/gatecli/farmdoc.go`).
On starts no listener: the hub's next `lym gate test` starts one, and until then the panel shows the farm down with that way forward.
The placement picker, shown while the farm is on, writes the prime's `beam.gate_host`, `auto` or `farm-first`.
`beam.gate_host` is a per-task setting read up the task's chain (`internal/dobbyengine/tasksetting.go`),
so the picker lists each beam or task whose own value overrides the prime's.
Each write runs one child verb from the hub's prime, `lym config gate --set farm.enabled=<bool>` or `lym config beam --set gate_host=<placement>`, with D10's `--why`,
and takes no lock of the view's own.
Each switch redraws from the state its write left, never from the click.
For a hub no farm machine is paired with the panel draws a one-line note.

Rationale: the farm switch writes the key the gate reads first, so off sends every new run of the hub to this machine and on lifts a disabled farm;
running the same verbs as `lym gate farm throttle` and `lym config` keeps one writer per setting.

### D9 — Actions run lym verbs as child processes

Every action the view offers, but the board writes of D12 and the autonomy switch of D10, runs one `lym` verb as a child process;
the autonomy switch is the one action the view calls in process, and its setter runs its own `lym config` child.
Each child runs in the worktree it acts on:
the run's worktree for run verbs, the hub's prime for config and farm verbs.
A fixed action table maps each action to its verb and argument shape;
every argument comes from values the server checked against the hub's records,
such as a slug the hub's board holds, a row of the run's recipe, a level of the enum, or a duration within the throttle verb's bound,
and free text, such as a decision or a finding, goes as one argument, never through a shell.
The child runs with an environment from which every lym session variable is dropped, `agentname.StrandNameEnv` among them,
so each verb sees the operator's own unnamed shell, which `lym loom parent-review answer`, `lym loom decision add --by operator` and the settling verbs admit
(the caller checks in `internal/loomcli/parentreview.go` and `internal/loomcli/decisioncmd.go`).
The child is logged, named by `selfexec.LymBinary`, and its refusal answers 422 and is shown under the item;
an inbox item leaves only when its source record changes.
The request waits on the child at most `actionChildWaitBound`, a named constant.
Past it the request stops waiting and the item shows the action as still running,
while the child runs on in its own group under its `runproc` record and a goroutine of the server goes on waiting on it,
so the bound cuts no verb's write.
That goroutine keeps the child's outcome on the item, its refusal included, and the item's next refresh shows it.
While the item's child runs, the item's actions are disabled and the item offers an end action instead, which ends that one child through `runproc.EndRecord`;
the end action starts no child, and the server takes it while closing (D1).
Each child starts in its own process group and registers with `runproc.ChildRecord` under the role `view-action`, a role `runproc` gains,
and under the owner of the run it acts on, or `HubOwner` for a verb in the prime,
so the run's `EndSubject` or the hub's teardown ends it.
The goroutine waiting on the child removes the record once the child ends, through a removal `runproc` gains, since it exports none today.
`lym fabric anchor`'s anchor move ends every process of each owner whose dobby it ends but those of the push, sync and orch roles (`internal/fabriccli/anchor.go:469`):
the hub owner and each local beam's slug for a move of the prime, and the beam's slug for a move of a beam (`dobbyWorktrees` in `internal/fabriccli/anchor.go`).
That would end a `view-action` child registered under any of those owners.
The move therefore waits, as it waits for a dobby pass in flight, until no owner it is about to end holds a live `view-action` record,
its waiting note naming each such child's verb and owner and, as the way forward, the end action on that child's item in the hub view of the owner's hub.
An action the view starts between that wait and the end is ended with those owners' processes, and its item shows the end;
that window is accepted, since the move is the operator's own verb and the action can be run again once the move is done.
The autonomy setter's own `lym config` child (D10) registers in no `runproc` directory and descends from no registered process,
so the move neither waits for it nor ends it, as with reed's autonomy buttons today.

Bound: the view can run only the verbs in its table, with the arguments their checks let through, and each verb keeps every refusal it has.
Any process that holds the token runs every action in the table as the operator's own unnamed shell:
`lym loom parent-review answer`, `lym loom decision add --by operator`, the halt-settling verbs, the autonomy, tenting and farm switches and every D12 board write.
Without the view, the shell guard refuses a run's agent any command that sets or reads `agentname.StrandNameEnv`; the view's child drops that variable for it.
D2's bound says which processes hold the token.

Rationale: running the verbs keeps every lock, refusal and record they hold, as reed's autonomy buttons already do.

### D10 — Header

The header follows the spec: H1 run counts by state, H2 gate slots with waiters and farm state,
H3 a dot per dobby and orch with the beam count,
H4 a bar per window of each account the D3 account overview returns, with its used share and reset time, and no bar when no engine keeps accounts,
H5 the count of inbox items the operator settles, and the autonomy and tenting switches.
H1's counts link to the run list filtered to the state once the Runs layout exists, and are plain counts before.
The autonomy switch writes the root's `beam.autonomy` through the autonomy buttons' own locked setter, which `internal/beamcli/autonomytoggle.go` holds today,
moved where reed's verb and the view both call it, so a click on the bar and one in the view are serialised and a click on the level already set writes nothing.
The moved setter takes the worktree location its caller hands it, the view's resolved by its CLI layer as D3 says, never a directory it resolves through `lymcwd` itself,
and takes the `--why` from its caller; its write stays a `lym config beam --set autonomy=<level> --why <why>` child,
whose process id it hands its caller once the child starts, for D1's closing 409.
After the write the view asks reed for a bar refresh through `reedengine.RequestBarRefresh`, as reed's verb does.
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
A4's and A6's links to the run appear once the Runs layout exists and are plain text before, as H1's counts are.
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
In dev mode the directory's layouts serve every hub, in place of each hub's `view.layouts`; a re-exec keeps the dev directory, which the state file holds.
`lym view open --dev <dir>` passes it on.
Against a running server that serves no dev directory or another one, `lym view open --dev <dir>` ends that server, once no action is in flight as D1's re-exec waits, its waiting note naming each action in flight, and starts one in dev mode on that directory;
`lym view open` without `--dev` against a dev-mode server ends it the same way and starts one without.
The old pages show D1's `lym view open` mark.

Bound: a writer of the dev directory, such as a run's agent editing its own worktree, tented or not, serves script on the dev-mode server's origin,
which the operator's browser runs with the cookie.
A server in dev mode therefore refuses every POST but D3's `/hubs`, so no action and no board write runs, and its header marks every page as dev mode.
A dev-mode server and a server without dev mode never share a port.
A server started with `--dev` binds a free port other than the one the state file names for a server without dev mode,
and the state file records every port a dev-mode server has bound;
a server without dev mode binds none of them, and takes a free port outside them instead.
A script left in an old dev-mode tab once the operator switches back then posts with a foreign Origin, which D2 refuses, though the browser sends it the new cookie.
Nor can it frame the new server's pages to have the operator click a real button there, since D2's policy carries `frame-ancestors 'none'`.
A per-server cookie name would not close this, since the browser sends every `127.0.0.1` cookie to every port.
A hub path a dev-mode server takes through `/hubs` is kept in the state file marked as taken in dev mode, unless the file already holds it unmarked,
and a serve without `--dev` drops every such path when it reads the file at start,
so a path a dev directory's script hands is listed only while the server refuses every POST.
The hub of the operator's own `lym view open --dev` is dropped the same way when the machine record lacks it, and `lym view open` from that hub lists it again.
Such a script can still read every panel the server shows and carry what it reads off by navigating the page, which the CSP does not block;
the record accepts that read and names it under Open risks.
`--dev` is the operator's flag: D1's refusal of a run agent's session covers it.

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
`docs/design/gui/spec.md` takes the hub in its URLs, the two new panels with their smallest sizes,
and the farm switch writing `gate.farm.enabled` with the placement picker writing `beam.gate_host`.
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

- D2's and D15's bounds: a run's agent outside a tent holds the token and runs every view action as the operator,
  and a writer of a dev directory reads every panel the dev-mode server shows.
  The record accepts both; the parent decides whether to accept them or to require a decision that keeps run agents out of the actions.

## Acceptance criteria

- D1: a tier1 test starts `lym view serve` against a test state directory, reads its state file, and sees a second serve refused while the first runs, and the first end once its idle bound passes.
- D1: a tier1 test replaces the server's binary and sees the server answer again on the same port with the same token;
  with a child verb in flight across the replacement, the server re-execs only once the child ended, and the child's refusal still shows under its item;
  with an in-process autonomy write in flight across the replacement, the server re-execs only once the write ended.
- D1: a tier0 test shows `lym view serve` and `lym view open` refuse a run agent's session.
- D2: a tier0 test of the handler shows a request without the cookie, with another Host, or a POST with another Origin refused;
  `/auth` with the right token setting an `HttpOnly`, `SameSite=Strict` cookie and answering the same-origin page that moves on to the layout;
  the page's `htmx-config` meta tag setting `responseHandling` to swap 409 and 422;
  and every response carrying the CSP with no inline script or style and with `frame-ancestors 'none'`, `no-store` and `nosniff`, and no rendered page holding a `style` attribute.
- D3: a tier1 test with two `hubforge` hubs in a test machine record, one stale entry, and a third hub handed by `open` only, shows the `hubs` panel listing the three live hubs;
  a hub with an unreadable record shows its cause while the others render;
  a fourth recorded hub reading the first's shortname is listed in the picker with both paths, and `/h/<shortname>` answers the refusal naming both;
  and a handed hub reading the shortname of a recorded hub at another path is listed beside it the same way.
- D3: a tier1 test shows a run another machine owns rendered with its actions disabled and the owner machine named.
- D4: a tier0 test shows the shipped template's layouts parse and pass validation, and a layout with a tile below its panel's smallest size, an unknown panel, or a tile past 12 columns refused with a message naming the tile, the panel and `view.layouts`.
- D5: the D3 test's `hubs` panel shows per hub its counts by state, one line per run in flight with halted runs marked, and the inbox count linked to that hub's Now layout.
- D6: a tier1 test with a held slot, a holder file whose lock is free, a queue ticket, a listener state record whose queue report holds this hub's run and another hub's,
  and tier-run records 1 and 30 hours old plus a carried one, shows the held run, the waiting run named by its worktree, this hub's farm run with its host, and the 1-hour run,
  and none of the free holder, the other hub's farm run, the 30-hour run or the carried record.
- D7: a tier0 test of the progress rendering shows a bar at elapsed over expected, a full amber bar with the overrun past it, elapsed alone with no expected time, and the wait for a waiting run.
- D8: a tier1 test clicks a farm machine row's throttle switch and sees `lym gate farm throttle on <farm-machine>` write the throttle record and the panel redraw from it;
  the farm switch off and on writes `false`, then `true`, to `gate.farm.enabled`, and the placement picker writes `farm-first` to the prime's `beam.gate_host`.
- D9: a tier1 test shows an action with an argument that fails its check, such as a slug the board lacks, refused before any child runs;
  a verb's refusal shown under the item while the item stays;
  and a child started from a server whose environment names a strand seeing no `LYM_STRAND_NAME`.
- D9: a tier1 test runs an action whose child outlasts `actionChildWaitBound` and sees the item shown as still running with its actions disabled and its end action offered,
  the child's later refusal shown on the item's next refresh, and the end action ending a second such child;
  a tier1 test of `lym fabric anchor` on the prime sees the move wait while the hub owner holds a live `view-action` record, and again while a local beam's slug holds one,
  its note naming the child.
- D10: a tier1 test shows the autonomy switch write `beam.autonomy` with the hub view's `--why` and redraw from the setting,
  and the tenting switch write `shuttle.tenting` into the hub's default layer and redraw from it.
- D11: a tier1 test with a halted run whose verdict is the operator's and one whose verdict is the orch's shows the first in A1 with its settling actions and the second in A2, uncounted in H5.
- D11: a tier0 test renders an A5 item from a `landingshed` pull-request record in a test hub with no GitHub client reachable, so the read makes no GitHub call.
- D12: a tier1 test applies each board write kind through the Board panel, including queue move, park and priority, and sees a stale-revision write answer the fresh entry.
- D12: a tier1 test shows `lym board open` opening the hub view's Board layout;
  a tier0 test shows `lym board serve` no longer exists and the registration check passes without it.
- D13: a tier0 test shows markdown with raw HTML rendered with the HTML dropped or escaped.
- D14: a tier1 test shows R2's strip and R3's rows from a run's status history, and R5 rendering a record the run wrote and listing one it has not reached greyed.
- D14: a tier0 test of the new aggregate in `internal/reportengine` shows cost by day and model from session records, with unknown-cost sessions counted apart.
- D15: a tier0 test shows `--dev` serving a template changed on disk on the next request, a dev-mode server refusing an action's POST,
  and a path posted to `/hubs` of a dev-mode server not listed by the next serve without `--dev`.
- D15: a tier1 test runs `lym view open --dev <dir>` and then `lym view open`, and sees the new server answer on a port other than the dev server's,
  and a POST carrying the dev server's Origin and the new cookie refused.
- PATTERN-hub-view: a tier0 test scans the production packages and finds none but `internal/hubview` (new) that starts an HTTP server,
  through `http.Server`, `http.Serve` or `http.ListenAndServe`; it lands in part 3 of D16, with the board server's removal.
- D16: Review: after part 1 alone, the shipped `view` template holds only the Now layout, and it passes D4's validation.
- D17: Review: `internal/heddleengine/glossary.md` carries the hub view line as D17 gives it.
- D18: Review: `docs/hub-view.md` (new) describes the verbs, the trust boundary with D2's bound, the URL shape, `view.layouts` and each panel;
  `docs/design/gui/spec.md` shows `/h/<shortname>/l/<layout>`, the `hubs` and `gate-runs` panels in its size table, and the farm switch writing `gate.farm.enabled`;
  `docs/overview.md` lists `internal/hubview` (new) and `internal/viewcli` (new) and no longer `internal/boardserve`;
  `docs/research/gui-contents-research.md`'s preamble and index entry name this task as acting on the study.

## PATTERN changes

- `PATTERN-hub-view` — adds: Serving a browser page: only `lym view`'s one machine-wide loopback server, cookie token, own-origin CSP; its actions run lym verbs as children from its action table, board writes in process. (test)

## Notes for the plan writer

- `internal/boardserve`'s checks and write handling are the model for D2 and D12; move them rather than rewrite them.
