---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/viewcli/open.go:47
    summary: "Names shared between viewcli and hubview are repeated literals, against PATTERN-code-conventions: the loopback address and origin, the hubs form field and the layout page URL"
    fix: "In internal/hubview/server.go export `func Origin(port int) string` returning \"http://\" + loopbackHost + \":\" + strconv.Itoa(port) and a `HubsPathField = \"path\"` constant; make `(*Server).origin()` return `Origin(s.cfg.Port)`, `serveHandedHub` read `r.PostFormValue(HubsPathField)` and the HubsRoute comment name the constant. In internal/viewcli/open.go delete `serverHost` and `serverOrigin`, call `hubview.Origin` at each use and build the form with `hubview.HubsPathField`. In internal/hubview/pages.go add `layoutPageURL(shortname, segment string) string` returning hubURL(shortname) + \"/l/\" + url.PathEscape(segment), call it from `layoutURL`, and use it in internal/hubview/hubspanel.go instead of the hand-built \"/h/\" ... \"/l/\" string."
    origin: lens:code-affected-set
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/hubview/pages.go:169
    summary: "The layout-name refusals never reach the page: a duplicate segment is silently served as the earlier layout, and an empty name redirects to an unrouted /l/ that answers a bare 404"
    fix: "findLayout returns the first match and validateLayout refuses a duplicate only at the later index, so that refusal cannot show. Split the name checks of validateLayout (internal/hubview/layout.go) into `validateLayoutName(cfg, index) error`, which validateLayout calls first. In internal/hubview/pages.go: serveLayout gives a layout whose name is refused no tab and passes each such refusal to framePage in a new `Refused []string`, which templates/frame.html shows as one line each above the grid; serveHub redirects to the first layout whose name passes and, when none does, answers 422 with refusal.html holding validateLayoutName(cfg, 0). Add one assertion to the existing tests in internal/hubview for a config with layouts `Now` and `now`."
    origin: lens:code-correctness
  - id: F3
    severity: LOW
    class: design
    location: internal/viewcli/open.go:103
    summary: "open wraps every hub refusal as \"none resolves here ... run it from a worktree of a hub\", so a hub with no shortname gets a false cause and two ways forward, and a no-prime refusal tells a CLI user to reload the page"
    fix: "In internal/viewcli/open.go let resolveWorkingHub mark which step failed: wrap only the lymcwd.CwdFrom and lymcwd.Resolve errors with the \"none resolves here ... run it from a worktree of a hub\" text, and return checkHandedHub's refusal unwrapped. In internal/viewcli/hubs.go drop \", then reload the page\" from refuseWithoutPrime and add it in readHub, the page's caller; hubs_test.go's expected cause string keeps its current text."
    origin: lens:code-correctness
  - id: F4
    severity: LOW
    class: design
    location: internal/viewcli/open.go:196
    summary: "A spawned server that exits at startup, such as on an undecodable state.json, is reported after 15 s as a hang whose way forward cannot work; the cause is only in server.log"
    fix: "In internal/viewcli/open.go reword the handToServer timeout refusal to: the server did not answer within the bound; way forward: read the server log <path> for why it ended and clear that cause, or, when its last pid line names a process that still runs, end that process, then run lym view open again."
    origin: lens:code-correctness
  - id: F5
    severity: LOW
    class: design
    location: internal/viewcli/open.go:183
    summary: "open decides once whether to spawn, so one run while a server is exiting polls 15 s without ever starting a new server and then refuses"
    fix: "In internal/viewcli/open.go give handToServer whether open already spawned; when it did not and a poll finds hubview.Live false, read the state's token into previousToken, call spawnServer once and go on polling within the same bound, and have openResult.Started report true for that spawn. Unverified: no existing test drives an exiting server."
    origin: handler
  - id: F6
    severity: LOW
    class: design
    location: internal/viewconfig/config.go:42
    summary: "A misspelt key inside a tile, such as colum, is dropped silently and the tile is drawn at column 0 with no refusal"
    fix: "Add `Unknown map[string]any` tagged `yaml:\",inline\"` to viewconfig.Tile, and have validateLayout (internal/hubview/layout.go) refuse a tile whose Unknown is not empty, naming the tile and its sorted unknown keys. Add that case as one row of TestValidateLayouts' refusals. Unverified: that lym config view and reconcile keep an unknown key inside a list element."
    origin: lens:code-correctness
  - id: F7
    severity: LOW
    class: design
    location: internal/hubview/pages.go:95
    summary: "The \"All hubs\" link of a refusal page goes to /, which redirects to the first hub even when that is the refused one, so no other hub is reachable from the page"
    fix: "Add `Hubs []pageLink` to refusalPage in internal/hubview/pages.go, fill it with hubLinks(hubs, Hub{}) minus the refused shortname on lookupHub's 409 and 422 pages, and render the links in templates/refusal.html. The / redirect stays as D4 gives it."
    origin: lens:code-correctness
  - id: F8
    severity: LOW
    class: design
    location: internal/hubview/templates/frame.html:5
    summary: "A panel refresh answering 409 or 422 swaps a whole refusal document into the tile, and htmx applies its title to the page, where it stays after the hub recovers"
    fix: "Add \"ignoreTitle\":true to the htmx-config meta content in internal/hubview/templates/frame.html."
    origin: lens:code-correctness
  - id: F9
    severity: NIT
    class: design
    location: internal/viewcli/hubs.go:36
    summary: "Every request resolves each handed hub's prime twice, and each resolution spawns git"
    fix: "In internal/viewcli/hubs.go split checkHandedHub into a helper that returns the absolute path, the prime location and the shortname, keep checkHandedHub as its path-only wrapper, and have listHubs build the handed hub from the helper's prime and shortname instead of calling ReadShortname and readHub again."
    origin: handler
  - id: F10
    severity: NIT
    class: design
    location: internal/hubview/layout.go:54
    summary: "tile.Col+tile.Width overflows for a col near the int maximum, so a tile far outside the grid passes validation"
    fix: "Replace `tile.Col+tile.Width > gridColumns` with `tile.Col > gridColumns || tile.Width > gridColumns-tile.Col`; the `tile.Col < 0` check before it keeps the subtraction from overflowing."
    origin: lens:code-correctness
  - id: F11
    severity: NIT
    class: design
    location: internal/hubview/server.go:180
    summary: "A valid /auth request carries the token but does not stamp the last request the idle exit measures from, which D1 words as any request carrying the token"
    fix: "In serveAuth call s.stampRequest() after the token check passes."
    origin: lens:code-scope
  - id: F12
    severity: NIT
    class: consistency
    location: docs/design/gui/01-header-inbox.svg:80
    summary: "The sketch's comment still names the layout URLs /l/now and siblings after spec.md moved to /h/<shortname>/l/<layout>"
    fix: "Reword the comment to name /h/<shortname>/l/now, /h/<shortname>/l/runs, /h/<shortname>/l/board and /h/<shortname>/l/cost."
    origin: lens:code-affected-set
  - id: F13
    severity: NIT
    class: consistency
    location: docs/hub-view.md:70
    summary: "The status-code sentence gives 422 for a layout that cannot be shown and omits that an unknown layout answers 404"
    fix: "Change the sentence to say that a shortname no hub reads, or a layout the hub does not have, answers 404."
    origin: lens:code-affected-set
---

### [BLOCKING] Shared names repeated as literals

**Location:** `internal/viewcli/open.go:47`, `internal/hubview/server.go`, `internal/hubview/hubspanel.go:46`
**Issue:** `serverHost` redeclares hubview's `loopbackHost`, and `serverOrigin` rebuilds `Server.origin()`.
The form field `"path"` is written in `handHub` and read in `serveHandedHub`.
`hubsPanel.Render` rebuilds the layout URL that `layoutURL` owns.
PATTERN-code-conventions asks for one named constant, and the constraints section makes each violation BLOCKING.

### [MEDIUM] Layout-name refusals are unreachable

**Location:** `internal/hubview/pages.go:169`
**Issue:** With layouts `Now` and `now`, both tabs open the first, and the second's refusal never renders.
A first layout with no name makes `/h/<shortname>` redirect to `/l/`, which no route serves.
Card 3 asks for both refusals, and `docs/hub-view.md` says such a layout is refused when opened.

### [LOW] open misreports a hub it refuses

**Location:** `internal/viewcli/open.go:103`
**Issue:** `resolveOpenDeps` wraps the shortname and no-prime refusals in the text for a directory outside any hub.

### [LOW] A server that died at startup reads as a hang

**Location:** `internal/viewcli/open.go:196`
**Issue:** `proc.Reap` drops the child's exit, so `open` waits the whole bound and then asks the operator to end a process that is gone.
Running `open` again fails the same way until the cause in the log is cleared, which the refusal does not ask for.

### [LOW] open never spawns after finding a server that is exiting

**Location:** `internal/viewcli/open.go:183`
**Issue:** `runOpen` reads `hubview.Live` once.
A server that holds the lock while shutting down reads as live, its closed listener gives `errNoServer`,
and once it is gone no poll starts another.
A rerun works.
The same single read lets a spawned `serve` lose the lock to a re-exec'd image that kept the token `open` skips, which ends in the same refusal and also clears on a rerun.

### [LOW] Misspelt tile keys pass silently

**Location:** `internal/viewconfig/config.go:42`
**Issue:** The plain `yaml.Unmarshal` drops unknown keys, and a dropped `col` or `row` reads as 0, which validates.

### [LOW] Refusal pages can dead-end

**Location:** `internal/hubview/pages.go:95`
**Issue:** Hubs are listed in shortname order, so a duplicated first shortname makes `/` answer the 409 whose only link is `/`.

### [LOW] A tile refusal renames the tab

**Location:** `internal/hubview/templates/frame.html:5`
**Issue:** The config swaps 409 and 422, `refusal.html` carries a `<title>`, and htmx applies it unless `ignoreTitle` is set.
A panel fragment carries no title, so the old one never returns.

### [NIT] Handed hubs are resolved twice per request

**Location:** `internal/viewcli/hubs.go:36`
**Issue:** `checkHandedHub` runs `PrimeOfHub`, and `readHub` runs it again on the same path.
Resolution per request is what D3 asks; the repeat is not.

### [NIT] Column bound overflows

**Location:** `internal/hubview/layout.go:54`
**Issue:** The sum wraps negative for a very large `col`.

### [NIT] /auth does not count as use

**Location:** `internal/hubview/server.go:180`
**Issue:** `ServeHTTP` stamps only on the cookie branch.
`open`'s `POST /hubs` stamps just before, so the effect is negligible.

### [NIT] Stale URL comment in the sketch

**Location:** `docs/design/gui/01-header-inbox.svg:80`
**Issue:** The comment names URLs the server does not route.

### [NIT] Status-code sentence misses the unknown layout

**Location:** `docs/hub-view.md:70`
**Issue:** `refuseLayout` answers 404.

## Rejected

- Idle check outside one lock (handler, focus entry 1): D1's one lock serves the action holds that a later part builds; the window left is microseconds after a full idle bound, and a request served in it has its handed hub persisted.
- State directory and log keep an existing mode (handler, focus entry 6): the state file and launcher, which hold the token, are hardened on each write, and the log holds no token.
- `view` added to `excludedModules` as a loosened check (handler): no covered module loses coverage, the card asks for the entry, and the commit carries a `Loosened-Check:` trailer naming the reason.
- Token files outside the credentials directory (noted by lens code-affected-set, not raised): D2 accepts a same-user reader and relies on the tent having no loopback access.
