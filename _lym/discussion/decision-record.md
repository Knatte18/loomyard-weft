## Goal

Hub view frame: lym view server, trust boundary, hubs and layouts

Takes: The record's D1 bar the hold of the re-exec and the idle exit on actions in flight, the closing 409 and the named process id of a hung autonomy child, which hub-view-actions builds: here the cobra subtree lym view with open and serve, the single-instance lock, the owner-only state file with pid, token, its own port, every dev-mode port and the handed hub paths with their dev marks (read and kept across a fresh serve as D1 says, written by this part with no dev mode yet), the bind rule, the re-exec onto a replaced binary through internal/selfexec keeping port and token, the idle exit, the watch loop under PATTERN-daemon-wakeups and its listing with the other unbounded waits, the served script's lym view open mark, the run-agent refusal of both verbs, and the logged spawn named by selfexec.LymBinary. D2 whole: the launcher page, /auth, the cookie, Host and Origin checks, the response headers and CSP, the per-layout stylesheet route, vendored htmx 2 with its htmx-config meta tag. D3 bar the rendering of a run another machine owns, which hub-view-actions builds: the hub list from hubregistry's Live read and the paths handed through POST /hubs, primeOfHub moved from internal/machinecli/forget.go into internal/hubgeom and called by machinecli and viewcli, the engine handed the prime's location and never importing lymcwd, the one-line cause of a hub that cannot be read. D4 whole: /h/<shortname>/l/<layout>, the redirect of /, the header's layout tabs and hub picker, the two-hubs-one-shortname refusal, the hub-wide config module view with key view.layouts whose template ships the Now layout, per-request validation, a panel as one template and handler refreshing every five seconds, filters through hx-push-url. The hubs panel is built here as D3 needs it, one block per live hub with its name, path and cause; D5's counts, run lines and inbox count come in hub-view-now. D17: the glossary line. Writes the first docs/hub-view.md and adds internal/hubview and internal/viewcli to docs/overview.md, steps of D18 that hub-view-board-cost completes.
Delivers: lym view open and lym view serve; a machine-wide loopback server with lock, state file, re-exec and idle exit under a new lymdirs directory; the auth flow, request checks, headers and CSP; the Now layout with the hubs panel listing every live hub; the view config module registered in configreg; primeOfHub in hubgeom; the glossary line; docs/hub-view.md and the overview lines.
Exports: hubview's server Run and its state-file read: called by viewcli's serve and open in this part. hubgeom's moved primeOfHub: called by machinecli's forget, setup and cli and by viewcli in this part. The view config module's LoadConfig, ConfigTemplate and ConfigSpec in internal/viewconfig (new), modelled on hibernateconfig: called by configreg's module list and by hubview's layout read in this part. The lymdirs name of the view's state directory: read by viewcli and hubview in this part. The panel interface, a template and handler handed its tile size: implemented by the hubs panel in this part.

## Scope

The part changes these packages:

- internal/hubview (about 2600 changed lines)
- internal/viewcli (about 700 changed lines)
- internal/viewconfig (about 150 changed lines)
- internal/hubgeom (about 60 changed lines)
- internal/machinecli (about 10 changed lines)
- internal/lymdirs (about 10 changed lines)
- internal/configreg (about 15 changed lines)
- cmd/lym (about 10 changed lines)
- internal/heddleengine (about 2 changed lines)
- docs (about 120 changed lines)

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

### D17 — The term hub view

The view is the hub view, added to lym's glossary at `internal/heddleengine/glossary.md` with the line:
**hub view**: lym's browser view of every hub on the machine, served by `lym view`, laid out in panels. Never: dashboard, GUI, board viewer.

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - layout-name-refusals-never-reach-page (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1: a tier1 test starts `lym view serve` against a test state directory, reads its state file, and sees a second serve refused while the first runs, and the first end once its idle bound passes.
- D1: a tier0 test shows `lym view serve` and `lym view open` refuse a run agent's session.
- D2: a tier0 test of the handler shows a request without the cookie, with another Host, or a POST with another Origin refused;
  `/auth` with the right token setting an `HttpOnly`, `SameSite=Strict` cookie and answering the same-origin page that moves on to the layout;
  the page's `htmx-config` meta tag setting `responseHandling` to swap 409 and 422;
  and every response carrying the CSP with no inline script or style and with `frame-ancestors 'none'`, `no-store` and `nosniff`, and no rendered page holding a `style` attribute.
- D3: a tier1 test with two `hubforge` hubs in a test machine record, one stale entry, and a third hub handed by `open` only, shows the `hubs` panel listing the three live hubs;
  a hub with an unreadable record shows its cause while the others render;
  a fourth recorded hub reading the first's shortname is listed in the picker with both paths, and `/h/<shortname>` answers the refusal naming both;
  and a handed hub reading the shortname of a recorded hub at another path is listed beside it the same way.
- D4: a tier0 test shows the shipped template's layouts parse and pass validation, and a layout with a tile below its panel's smallest size, an unknown panel, or a tile past 12 columns refused with a message naming the tile, the panel and `view.layouts`.
- D17: Review: `internal/heddleengine/glossary.md` carries the hub view line as D17 gives it.
