## Goal

Hub view actions: verbs as children, header, farm switches, inbox actions and dev mode

Takes: hub-view-frame's server and hub-view-now's panels and inbox read. D1's remaining steps: the re-exec and the idle exit held while any action is in flight (a D9 child, the D10 autonomy setter, and later D12's board writes through the same hold), one server lock over an action's start and the watch loop's checks, the closing mark and its 409 answering every new action but D9's end action, the hung autonomy child's process id named on the switch, in the 409 and in D15's waiting note, proc.ReapInheritedChildren before a child starts. D3's last step: a run another machine owns rendered from its pushed records through an export internal/fabricengine gains, with the age of its last push, and its actions disabled with a tooltip naming the owner machine. D8 whole: the farm panel, each farm machine row's throttle switch running lym gate farm throttle, the farm switch writing gate.farm.enabled and the placement picker writing the prime's beam.gate_host through lym config children with D10's --why, the beams and tasks overriding beam.gate_host listed through an export of internal/dobbyengine; the throttle record's reader moves from internal/gatecli/farmthrottle.go into internal/gateslot so hubview reads it through its owner and gatecli keeps calling it. D9 whole: the fixed action table, checked arguments, the child environment with every lym session variable dropped, 422 refusals under the item, actionChildWaitBound, the waiting goroutine keeping the outcome, the end action through runproc.EndRecord, the runproc role view-action and the record removal runproc gains, and lym fabric anchor's move waiting while an owner it ends holds a live view-action record. D10 whole: H1 to H5, the autonomy setter moved from internal/beamcli/autonomytoggle.go into internal/hubgeom taking its caller's location and --why and handing back the child's pid, reedengine.RequestBarRefresh after the write, the tenting switch in the default layer showing on and off; H1's links stay plain until hub-view-runs. D11's actions: A1's settling actions, A3's answer form, A5's pr-continue, all through D9. D15 whole: --dev on serve and open, the dev directory read per request with reload, its layouts serving every hub, the restart between modes waiting as D1's re-exec waits, the POST refusal bar /hubs, the dev header mark, the port separation and dev-marked hub paths dropped by a serve without --dev. D16: D16's part 1 is filed as hub-view-frame, hub-view-now and this part, so its Review reads the view template after this part lands, holding the Now layout alone.
Delivers: Every action of the Now layout running as the operator through the action table; the header H1 to H5 with the autonomy and tenting switches; the farm panel with its throttle, farm and placement switches; the inbox's actions; dev mode; runproc's view-action role and record removal; the anchor move's wait; docs/hub-view.md's actions, trust bound and dev mode.
Exports: runproc's RoleViewAction and its record removal: called by hubview's action runner in this part, and the role read by fabriccli's anchor wait in this part. hubgeom's moved autonomy setter: called by beamcli's autonomy verb and by hubview's autonomy switch in this part. fabricengine's read of another machine's pushed run records with the push age: called by hubview's run read in this part. dobbyengine's listing of the beams and tasks whose own beam.gate_host overrides the prime's: called by hubview's placement picker in this part. gateslot's moved throttle record reader: called by gatecli's throttle status and by hubview's farm panel in this part. hubview's action table and child runner: called by the inbox, header and farm panel in this part, and by R8 in hub-view-runs.

## Scope

The part changes these packages:

- internal/hubview (about 2700 changed lines)
- internal/viewcli (about 250 changed lines)
- internal/runproc (about 70 changed lines)
- internal/fabriccli (about 90 changed lines)
- internal/fabricengine (about 150 changed lines)
- internal/hubgeom (about 250 changed lines)
- internal/beamcli (about 20 changed lines)
- internal/dobbyengine (about 60 changed lines)
- internal/gatecli (about 40 changed lines)
- internal/gateslot (about 60 changed lines)
- docs (about 60 changed lines)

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - cli-cobra-viewcli-line-stale (class consistency, severity MEDIUM, open in rounds 1)
  - dev-dir-symlink-escape (class design, severity MEDIUM, open in rounds 1)
  - dobby-pass-cut-during-view-action-wait (class design, severity MEDIUM, open in rounds 1)
  - tierpurity-allowlist-without-loosened-check (class consistency, severity MEDIUM, open in rounds 1)
  - windows-cancel-refuses-own-record (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1: a tier1 test replaces the server's binary and sees the server answer again on the same port with the same token;
  with a child verb in flight across the replacement, the server re-execs only once the child ended, and the child's refusal still shows under its item;
  with an in-process autonomy write in flight across the replacement, the server re-execs only once the write ended.
- D3: a tier1 test shows a run another machine owns rendered with its actions disabled and the owner machine named.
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
- D15: a tier0 test shows `--dev` serving a template changed on disk on the next request, a dev-mode server refusing an action's POST,
  and a path posted to `/hubs` of a dev-mode server not listed by the next serve without `--dev`.
- D15: a tier1 test runs `lym view open --dev <dir>` and then `lym view open`, and sees the new server answer on a port other than the dev server's,
  and a POST carrying the dev server's Origin and the new cookie refused.
- D16: Review: after part 1 alone, the shipped `view` template holds only the Now layout, and it passes D4's validation.
