---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: "_lym/plan/03-hubview-layouts-panels.md#hubsPanel"
    summary: "The hubs panel's filter links hx-get the panel route with no hx-target, so the answer swaps into the clicked link itself. The tile's own hx-get, rendered by card 4 with the page's query at render time, keeps the unfiltered query, so the next five-second refresh puts the unfiltered list back while the address bar keeps ?hubs=unreadable. D4's filter through the URL does not hold."
    fix: "In card 3's hubsPanel paragraph, make each filter link an hx-get of the page URL itself (/h/<shortname>/l/<layout>, with ?hubs=unreadable for the unreadable filter and no query for all hubs), with hx-target=\"body\" and hx-push-url=\"true\". The server then re-renders the frame, and card 4 already gives every tile an hx-get carrying the page's query, so every later refresh keeps the filter. Building that URL needs the layout segment, which F2 adds to PanelRequest. Card 3's hubsPanel subtest asserts the links' hx-get, hx-target and hx-push-url values. Card 4's TestServer adds an assertion to its existing layout-page row: /h/<shortname>/l/now?hubs=unreadable renders the tile's hx-get carrying hubs=unreadable. Unverified, because the vendored file is not yet in the repository: that htmx 2.0.4 swaps the body content of a full-page answer into a body target."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: "_lym/plan/03-hubview-layouts-panels.md#PanelRequest"
    summary: "PanelRequest carries the hub, the hubs, the size and the query, but not the page's layout, and the panel route /h/<shortname>/p/<panel>?w=&h= carries no layout either. So hubsPanel cannot build the page URL its hx-push-url names. The panel route's w and h also arrive in the query the panel reads back, and card 4 never says they are stripped."
    fix: "Card 3 adds a Layout field to PanelRequest (the page's layout segment) and states that Query is the page's query without the panel route's own parameters. Card 4's tile hx-get names the panel route with the layout as a parameter beside w and h, for example /h/<shortname>/p/<panel>?l=<segment>&w=<cols>&h=<rows>&<page query>. The panel handler moves l, w and h into PanelRequest's Layout and Size and hands every other parameter on as Query."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: "lens:guard-reach"
    location: "_lym/plan/04-hubview-server.md#Server.ServeHTTP"
    summary: "The 404 for an unknown shortname, the 409 for two hubs of one shortname and the 422 for a hub with a Cause guard only GET /h/<shortname>. A bookmark or a tile refresh reaches /h/<shortname>/l/<layout>, /s/<layout>.css and /p/<panel> directly. There a cause hub's zero ConfigDirs reaches viewconfig.LoadConfig, which fails with configengine's 'neither an anchor nor a board dir was told' (internal/configengine/config.go:199-205) and shows as a misleading 422 naming view.layouts. That contradicts card 3's claim that no route reads a zero ConfigDirs. For a shared shortname, these routes leave unsaid which hub is served."
    fix: "In card 4's Routes, state that every /h/<shortname>/... route first resolves the shortname through one lookup, which answers the 404, the 409 naming both paths, and the 422 with the cause before the route's own work. Card 3's sentence about a zero ConfigDirs then holds as written."
  - id: F4
    severity: MEDIUM
    class: design
    origin: "lens:guard-reach"
    location: "_lym/plan/04-hubview-server.md#Server.lastRequest"
    summary: "lastRequest is stamped only by an authorized request, and no initial value is stated. Before the first request, card 5's idle check computes Now less the zero time, which is past any bound, so the server exits at its first wake, about a second after start. That wake can come before open's POST /hubs, and the same happens after each re-exec. The board server avoids this by stamping lastAPI with cfg.Now() in NewServer (internal/boardserve/server.go:76-89)."
    fix: "Card 4 states that NewServer sets the last authorized request to Now() when it builds the server, so the idle bound runs from the server's start, and from the new image's start after a re-exec. Card 5's idle row in TestRun starts the fake clock at the server's build and advances it past IdleBound."
  - id: F5
    severity: MEDIUM
    class: design
    origin: "lens:guard-reach"
    location: "_lym/plan/05-hubview-lifecycle.md#Run"
    summary: "Step 2 writes the state file with the new token before step 3 binds, so between the two writes the file holds the new token beside the previous PID and port. Card 7's open accepts a state whose token is not the previous one, whose lock is held and whose PID runs. That passes on the step-2 write when the PID is recycled, or when it is the server's own PID written early. open then sends handHub, with the cookie, to a port not yet bound, or to one step 3 then leaves. Because handHub doubles as the probe outside the bounded wait, open refuses instead of waiting. boardserve writes its state once, after the bind (internal/boardserve/run.go)."
    fix: "In card 5's Run, step 2 reads the previous State and filters the handed paths but writes nothing. Step 3 writes the whole record once, after the bind: PID, Token, Port, the kept Hubs, DevDir and DevPorts. A Hubs list is then never lost across an idle exit, because no write precedes the bind. Card 7's open keeps its readiness check unchanged."
  - id: F6
    severity: MEDIUM
    class: design
    origin: handler
    location: "_lym/plan/04-hubview-server.md#Server.ServeHTTP"
    summary: "The htmx-config meta tag's responseHandling is described as swapping 409 and 422 'besides' htmx 2's default entries, with no order given. htmx applies the first entry whose code matches, so a 409 or 422 entry after the default [45].. entry never swaps. TestServer's row only checks that the decoded list 'swaps 409 and 422', so a list with the entries appended at the end passes it."
    fix: "In card 4's frame.html description, state the list's order: entries for 409 and 422 with swap true come first, followed by htmx 2's defaults in their order (204 no swap, [23].. swap, [45].. error, ... no swap). TestServer's meta-tag row asserts that the first entry whose code pattern matches 409, and the first that matches 422, carries swap true. Unverified, since htmx 2.0.4 is not yet vendored: the first-match rule of htmx 2's responseHandling."
  - id: F7
    severity: MEDIUM
    class: design
    origin: handler
    location: "_lym/plan/04-hubview-server.md#Server.ServeHTTP"
    summary: "view.js shows #gone for good once any refresh fails. During a re-exec the listener closes until the new image binds, so a tile refresh in that gap gets htmx:sendError. The page then says the server ended and names lym view open, even though the refreshes go on and D1 keeps port and token so that open pages stay live."
    fix: "In card 4's static files paragraph, view.js also listens for htmx:afterRequest. When its detail reports the request successful, it sets hidden on #gone again, so the line shows only while refreshes keep failing. TestServer is unchanged, since it pins no script behaviour. Unverified, since the vendored file is not yet in the repository: that htmx 2.0.4's htmx:afterRequest carries detail.successful."
  - id: F8
    severity: LOW
    class: design
    origin: "lens:guard-reach"
    location: "_lym/plan/05-hubview-lifecycle.md#TestRun"
    summary: "The TestRun row where CheckBinary calls beforeExec and then returns builds a state production never reaches, because a real exec either replaces the process or calls failed (internal/selfexec/selfexec.go:89-99). In that row the first Run's loop keeps waking with its listener and lock closed, and it can rewrite the state file while the row's following Run with KeepIdentity serves."
    fix: "In card 5's TestRun, drop the beforeExec-only row. Take the KeepIdentity follow-up from the row whose CheckBinary calls beforeExec and then failed: once that Run returns with the lock free, assert the state file kept the token and port, then start a Run with KeepIdentity and assert it serves on that port with that token."
  - id: F9
    severity: LOW
    class: consistency
    origin: "lens:affected-set"
    location: "_lym/plan/07-viewcli-verbs.md#newRoot"
    summary: "Card 7 mounts viewcli.Command() but leaves view out of root.Long's Available modules list (cmd/lym/main.go:230). clitree_test.go's check that root.Long names every mounted module (lines 144-155) passes only because the word 'reviewed' in root.Long contains 'view', so lym --help never lists the module while the guard stays green. Adding the word rewrites the Long literal, so the ref belongs under Edit rather than Extends. The lens repo-invariants raised the same gap."
    fix: "In card 7, move cmd/lym#newRoot from **Extends:** to **Edit:**. In its Intent, state that newRoot both adds viewcli.Command() to root.AddCommand and adds view to the Available modules list in root.Long. validate-plan --overlay with this move reports no blocking finding, the same as its {} baseline."
  - id: F10
    severity: LOW
    class: design
    origin: handler
    location: "_lym/plan/06-viewcli-hub-list.md#TestListHubs"
    summary: "TestListHubs gives each hub its own shortname before recording it and then has hub D 'rewritten to one'. If D is recorded under its own shortname and rewritten afterwards, hubregistry's Live drops D, because its Bolt record no longer reads the recorded shortname (internal/hubregistry/hubregistry.go:143-160). The picker and /h/one assertions then fail. The stale entry also leaves the file on any Record call that follows it (entryGone, hubregistry.go:82-97), so its place in the order is load-bearing."
    fix: "In card 6's TestListHubs paragraph, state that D's Bolt record is rewritten to one before D is recorded, and that D is recorded under one. Also state that the stale entry is recorded last, so the machine record holds it when listHubs reads it."
  - id: F11
    severity: NIT
    class: scope
    origin: handler
    location: "_lym/plan/05-hubview-lifecycle.md#watchServer"
    summary: "Card 5 adds 'the file holding watchServer' to cmd/lym/daemonwakeups_test.go's unboundedWaitFiles but never names that file, so the list entry, which must name an existing module-relative path, is left to the implementer."
    fix: "In card 5's Intent, name the file that holds Run and watchServer, for example internal/hubview/run.go, and state that unboundedWaitFiles gains that path."
---

### [BLOCKING] The hubs panel's filter does not survive the next refresh

**Location:** `_lym/plan/03-hubview-layouts-panels.md#hubsPanel`

**Issue:** Card 3 gives each filter link an `hx-get` on the panel route and an `hx-push-url` naming the page URL. It names no `hx-target`, and htmx's default target is the element that made the request, so the panel's markup is swapped into the clicked link. Card 4 renders each tile with `hx-get` naming the panel route with the page's query at render time and `hx-trigger="load, every 5s"`. A filter click changes the address bar, not the tile's attribute, so within five seconds the tile refreshes with the unfiltered query and the filter is gone from the page. D4's filter through the URL fails in the browser, though a reload would show it.

### [MEDIUM] PanelRequest cannot build the page URL hx-push-url names

**Location:** `_lym/plan/03-hubview-layouts-panels.md#PanelRequest`

**Issue:** The pushed URL is `/h/<shortname>/l/<layout>?…`. PanelRequest holds no layout, and the panel route `/h/<shortname>/p/<panel>` carries none. Card 4 says the panel renders "with the page's query", but the route's own `w` and `h` share that query string, and no card says they are removed before the panel reads its filter.

### [MEDIUM] The 404, 409 and 422 hub guards cover only /h/<shortname>

**Location:** `_lym/plan/04-hubview-server.md#Server.ServeHTTP`

**Issue:** The layout, stylesheet and panel routes look up the same hub but repeat none of the three answers. For a cause hub, `LoadConfig` over a zero `ConfigDirs` fails in `configengine.load` (`internal/configengine/config.go:199-205`), and card 4's config-read 422 then blames `view.layouts`.

### [MEDIUM] The idle bound has no starting point

**Location:** `_lym/plan/04-hubview-server.md#Server.lastRequest`

**Issue:** Card 5's watch loop ends the server once `Now` less `lastRequest` reaches `IdleBound`. Card 4 stamps the time only on authorized requests and states no initial value. A zero time makes the first wake exit, which can come before `open`'s hand of its hub. `boardserve.NewServer` sets `lastAPI: cfg.Now()` (`internal/boardserve/server.go:76-89`).

### [MEDIUM] The state file names a new token before the port is bound

**Location:** `_lym/plan/05-hubview-lifecycle.md#Run`

**Issue:** Step 2 writes the token before step 3 binds and writes PID and port. Card 7's readiness check reads token, lock and a running PID, and never checks that the port answers. `handHub`, its only probe, runs once after the wait, where `boardcli`'s `answeringState` probes inside the wait (`internal/boardcli/serveopen.go`). A step-2 record with a recycled or early PID therefore sends the cookie to a stale port and fails the open.

### [MEDIUM] The responseHandling order is unspecified

**Location:** `_lym/plan/04-hubview-server.md#Server.ServeHTTP`

**Issue:** htmx matches `responseHandling` entries in order. "Besides the default entries" leaves room for an implementation that appends the 409 and 422 entries after `[45]..`, which htmx never reaches. The planned assertion that the decoded list swaps 409 and 422 cannot tell the two orders apart.

### [MEDIUM] The lym view open line stays up after a transient failure

**Location:** `_lym/plan/04-hubview-server.md#Server.ServeHTTP`

**Issue:** card 5's `beforeExec` closes the listener before the exec, and the new image binds the same port after it. A refresh in between fails with `htmx:sendError`, and `view.js` reveals `#gone` and never hides it. The page then shows the line D1 reserves for a page whose server ended, though it goes on refreshing.

### [LOW] TestRun's beforeExec-only row builds an unreachable state

**Location:** `_lym/plan/05-hubview-lifecycle.md#TestRun`

**Issue:** `CheckWith` runs `beforeExec`, then execs, and calls `failed` only when the exec fails (`internal/selfexec/selfexec.go:89-99`). No production path returns from `CheckBinary` after `beforeExec` without one of the two. The row then leaves the first `Run` looping against a closed listener and lock while a second `Run` serves.

### [LOW] root.Long does not list the view module

**Location:** `_lym/plan/07-viewcli-verbs.md#newRoot`

**Issue:** `cmd/lym/clitree_test.go:144-155` requires `root.Long` to name every mounted module, using `strings.Contains`. `root.Long` already holds "a reviewed change" (`cmd/lym/main.go:217-218`), so the check passes while the Available modules list at `cmd/lym/main.go:230` omits `view`.

### [LOW] TestListHubs' fixture order decides whether hub D and the stale entry exist

**Location:** `_lym/plan/06-viewcli-hub-list.md#TestListHubs`

**Issue:** `Live` keeps an entry only while its Bolt record reads the recorded shortname, and `Record` drops every other entry `entryGone` marks gone. The card leaves the order of D's rewrite and its record unstated, and also where the stale entry falls among the `Record` calls.

### [NIT] The listed wait file is unnamed

**Location:** `_lym/plan/05-hubview-lifecycle.md#watchServer`

**Issue:** `unboundedWaitFiles` holds module-relative file paths. Card 5 creates `watchServer` as a symbol and never says which file holds it.

## Rejected

- repo-invariants finding 1 (card 5's batch gate runs the test-only-code guard before card 7 makes hubview reachable): `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` carries `//lym:only upkeep` (`cmd/lym/testonlycode_linux_test.go:84-85`), so neither the card gate nor the batch gate runs it.
- repo-invariants finding 3 (registering `view` may push `lym config`'s Long past the 2000-byte cap): the affected-set lens measured that Long at 1976 bytes on the installed binary, and `view` adds about 12 bytes to its two module lists, which stays under the cap. No defect.

## Focus entries settled as no defect

- Card 3, D4: skipping a hub with a Cause in the redirect of `/` is sound, since `/h/<shortname>` of such a hub answers 422.
- Card 4, htmx under D2's CSP: `includeIndicatorStyles: false` stops htmx inserting a `<style>` element, and `allowEval: false` leaves `hx-trigger="load, every 5s"` working.
- Card 4, history: `hx-push-url` history handling stores no token, since the cookie is HttpOnly.
- Card 4, events: a 401 after a restart with a new token raises `htmx:responseError` and shows the `lym view open` line as intended. Swapped 409 and 422 answers raise no error event.
- Card 5, selfexec: `CheckWith` calls `beforeExec` right before the exec and `failed` only on a failed exec, as the card assumes. It runs on the watch loop's goroutine, which is `Run`'s own, so closing the listener and server in `beforeExec` cannot make `Run` return before the exec.
- Card 5, locks: `FileLock`'s descriptor is opened close-on-exec. `TryAcquireWriteLock` tries without blocking, and a stat before it can avoid creating the directory, as `boardserve.Live` does.
- Card 5, records: `internal/state` keeps unknown keys on every write (`internal/state/keep.go`).
- Card 6, hub sources: `Live` drops a stale path and keeps a hub with no resolvable prime. Each shortname comes from the hub's Bolt `.lym-shortname` through `ReadShortname`.
- Card 7, serve outside a hub: `lym view serve` runs from the state directory, since the root's hooks need no hub.
- Card 7, named helpers: `proc.Detach`, `proc.Reap`, `selfexec.LymBinary`, `IsRunAgentSession`, `clihelp.Execute` and `lymbin.RunWithEnv` exist and behave as claimed.
- Cards 1 and 2: their affected sets are complete, apart from F9's list in card 7.
- Tier0 budget: the per-card estimates, about 3 seconds in all, are credible against the board server's like tests.

## Focus departures

- "Card 4 htmx behaviour: read the vendored version's defaults and settle whether the responseHandling list, the includeIndicatorStyles and allowEval settings, the history handling behind hx-push-url and the two events view.js listens for behave as the card says under D2's CSP, including for swapped 409 and 422 answers and for a 401 after a restart with a new token." The vendored htmx 2.0.4 file is not yet in the repository, since card 4 creates it, and this review fetched nothing from the web. The defaults were therefore judged from htmx 2's documented configuration, and each fix that rests on them names that fact as unverified.
