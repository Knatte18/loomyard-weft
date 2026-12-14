# Card 4 — hubview-server

**Create:**
- `internal/hubview/static/htmx.min.js`
- `internal/hubview/static/view.js`
- `internal/hubview/static/auth.js`
- `internal/hubview/static/view.css`
- `internal/hubview/static/htmx.LICENSE`
- `internal/hubview/templates/frame.html`
- `internal/hubview/templates/auth.html`
- `internal/hubview/templates/refusal.html`
- `plan:internal/hubview#ServerConfig` -> `type ServerConfig struct`
- `plan:internal/hubview#Server` -> `type Server struct`
- `plan:internal/hubview#NewServer` -> `func NewServer(cfg ServerConfig) *Server`
- `plan:internal/hubview#Server.ServeHTTP` -> `func (s *Server) ServeHTTP(w http.ResponseWriter, r *http.Request)`
- `plan:internal/hubview#Server.lastRequest` -> `func (s *Server) lastRequest() time.Time`
- `plan:internal/hubview#Server.handed` -> `func (s *Server) handed() []string`
- `plan:internal/hubview#CookieName` -> `func CookieName(port int) string`
- `plan:internal/hubview#HubsRoute` -> `const HubsRoute = "/hubs"`
- `plan:internal/hubview#TestServer` -> `func TestServer(t *testing.T)`

**Edit:**
- `internal/hubview/doc.go`

**Uses:**
- `plan:internal/hubview#Hub`
- `plan:internal/hubview#panels`
- `plan:internal/hubview#layoutSegment`
- `plan:internal/hubview#validateLayout`
- `plan:internal/hubview#layoutStylesheet`
- `plan:internal/viewconfig#LoadConfig`
- `internal/boardserve#Server.ServeHTTP`

**Intent:** Add the hub view's HTTP handler: the trust boundary of D2 and the URLs, frame and hub picker of D3 and D4.

`ServerConfig` holds `Token`, `Port`, `Handed []string` (the hub paths `open` handed, kept from the state file), `ListHubs func(handed []string) []Hub`,
`CheckHub func(path string) (string, error)` (resolves a handed path to its absolute form or refuses it, D3's check), `HandedChanged func(handed []string) error` (persists the list) and `Now func() time.Time`, nil being the wall clock.
`ListHubs` runs on each request, so every page reads the hubs as they stand.

Request checks, in `ServeHTTP`, before any route:
the Host must be `127.0.0.1:<port>`, else 421, naming `http://127.0.0.1:<port>/` as the address to use;
every response, refusals included, carries `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`, no CORS header, and the Content-Security-Policy
`default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'self'; base-uri 'none'; form-action 'self'; frame-ancestors 'none'`, one named constant;
every route but `/auth` needs the cookie `CookieName(port)`, `lym_view_<port>`, whose value equals the token, compared with `subtle.ConstantTimeCompare`, else 401 naming `lym view open` as the way to a fresh page, since a server that ended and was started again drew a new token.
The cookie's name carries the port because a browser sends a `127.0.0.1` cookie to every port, so a dev-mode server and a server without dev mode (D15) never overwrite each other's cookie.
The static files and the stylesheet route need the cookie too: `auth.html` loads `/static/auth.js` from the server's own origin after the 200 that set the cookie, so a `Strict` cookie goes with that same-site request.
Every POST needs an `Origin` equal to `http://127.0.0.1:<port>`, an absent one included, else 403 naming that a write comes only from the server's own page.
Each request that passes the cookie check stamps the server's last authorized request, which `lastRequest` returns for the idle exit.
`NewServer` sets that time to `Now()`, so the idle bound runs from the server's start, a re-exec'd image's own included.
What this lets through is bounded as D2's Bound says: a same-user process that reads the owner-only state file holds the token, and only tenting keeps a run's agent from the loopback address.

Routes:
- `GET /auth?token=<t>&hub=<shortname>`: a wrong token is 401 naming `lym view open`; the right one answers 200 with `Set-Cookie: lym_view_<port>=<token>; Path=/; HttpOnly; SameSite=Strict`
  and `templates/auth.html`, a page on the server's own origin carrying `<meta name="lym-next" content="/h/<shortname>">` and `<script src="/static/auth.js">`, which replaces the location with that URL.
  The cookie is set on a 200 page rather than a redirect, since a `Strict` cookie is not sent on a navigation a `file://` page started (Constraints).
- `GET /` redirects 302 to `/h/<shortname>` of the first hub in `ListHubs` order that has a shortname and no `Cause`; with none it answers a page listing the hubs' causes and naming `lym view open` run from a hub's worktree as the way forward.
- Every `/h/<shortname>...` route first resolves the shortname through one lookup, which answers these before the route's own work:
  an unknown shortname is 404 naming `/` as the way to the hubs;
  two live hubs reading the shortname are 409 with `templates/refusal.html`, naming both paths
  and the way forward `hubregistry`'s `Lookup` gives: remove the extra clone, since a recorded shortname never changes;
  a hub with a `Cause` is 422 with the refusal page showing the cause and its way forward, and every other hub's pages render.
  The input reaching the 409 is a handed hub, or a second recorded clone, whose Bolt record reads a shortname another live hub reads.
- `GET /h/<shortname>` redirects to the hub's first layout, at `/h/<shortname>/l/<layoutSegment>`.
- `GET /h/<shortname>/l/<layout>`: reads the hub's layouts through `viewconfig.LoadConfig(hub.ConfigDirs)` on each request and finds the layout whose `layoutSegment` is `<layout>`; an unknown layout is 404 naming the hub's first layout.
  A config that does not read answers 422 naming the key `view.layouts`, the error and the way forward to change it with `lym config view` from the prime.
  A layout `validateLayout` refuses answers 422 with the refusal page naming the layout, tile, panel, size and `view.layouts`, while the hub's other layouts still render.
  Otherwise it answers `templates/frame.html`: the header with one tab per layout, its name as the config gives it and each a plain link, and the hub picker listing every live hub with a shortname, two of one shortname each with its path;
  in its `<head>`, `<link>`s to `/static/view.css` and to the layout's stylesheet and `<script src>`s to `/static/htmx.min.js` and `/static/view.js`,
  none in the body, since htmx runs the scripts of a body it swaps in;
  the meta tag `<meta name="htmx-config" content='{"includeIndicatorStyles":false,"allowEval":false,"responseHandling":[...]}'>`,
  whose `responseHandling` htmx reads in order, taking the first entry that matches:
  409 and 422 with `swap` true and no `error`, then htmx 2's defaults (204 no swap, `[23]..` swap, `[45]..` no swap and error);
  one element per tile with class `tile-<index>`, with `hx-trigger="load, every 5s"` from `panelRefresh`,
  whose `hx-get` names the panel route `/h/<shortname>/p/<panel>?l=<layout>&w=<cols>&h=<rows>` followed by the page's query;
  and a hidden line, `<p id="gone" hidden>`, naming `lym view open`. No element carries a `style` or `hx-on` attribute.
- `GET /h/<shortname>/s/<layout>.css` answers `layoutStylesheet` as `text/css`.
- `GET /h/<shortname>/p/<panel>?l=<layout>&w=<cols>&h=<rows>` renders the panel at that size, refusing 422 a size below its smallest or a panel `panels()` lacks, naming the panel's smallest size or the known panels.
  The handler moves `l`, `w` and `h` into `PanelRequest`'s `Layout` and `Size` and hands every other parameter on as `Query`.
- `GET /static/<file>` answers the embedded files of `static/`.
- `POST /hubs` with a form field `path`: `CheckHub` resolves it or the answer is 422 naming its cause; a path already held counts once; the list goes to `HandedChanged`, and the answer is 204.
  This lets a token holder add a hub path to the list, and the path passes only when a prime resolves from it and its Bolt record reads a shortname (D3).

Static files: `htmx.min.js` is htmx 2.0.4 vendored whole from `https://unpkg.com/htmx.org@2.0.4/dist/htmx.min.js`, its Zero-Clause BSD notice in `htmx.LICENSE`;
`view.js` listens on `document` for htmx's `htmx:sendError` and `htmx:responseError` and, once a refresh fails, removes `hidden` from `#gone`,
so a page whose server ended names `lym view open` (D1);
it also listens for `htmx:afterRequest` and, when `detail.successful` is true, sets `hidden` on `#gone` again,
so a refresh that fails while a re-exec has the listener closed leaves no line behind;
`auth.js` reads `lym-next` and calls `location.replace`;
`view.css` is the dark frame of `docs/design/gui/spec.md`, a 12-column grid with rows of 100 px. No Node build step.
Pages render through `html/template`, so a path or cause is escaped.
`doc.go` gains the trust boundary and the URL scheme.

`TestServer` is tier0 and drives the handler through `httptest` with `ListHubs` returning hand-built hubs whose `ConfigDirs` have a `Board` naming a temporary directory holding no `_lym/config/view.yaml`.
Its rows: a request without the cookie is 401, one with another Host 421, a POST carrying the valid cookie with another Origin and one with none exactly 403;
`/auth` with the right token sets an `HttpOnly`, `SameSite=Strict` cookie named `lym_view_<port>` and answers 200 with the page whose meta names `/h/<shortname>`, and with a wrong one 401;
`GET /` redirects to the first hub without a `Cause`, skipping one with a cause listed before it;
the layout page `/h/<shortname>/l/now` carries `<p id="gone" hidden>` naming `lym view open` and the `view.js` script tag,
and its `htmx-config` meta tag decodes to `includeIndicatorStyles` false, `allowEval` false and a `responseHandling`
whose first entry matching 409, and first matching 422, has `swap` true;
`/h/<shortname>/l/now?hubs=unreadable` renders the tile's `hx-get` carrying `hubs=unreadable`;
every response of the run carries the exact CSP, `no-store` and `nosniff` and no `Access-Control-Allow-Origin`;
every HTML body of the run holds no `style` attribute, `<style>` element, inline `<script>` without `src`, or `hx-on`;
and `POST /hubs` with a path `CheckHub` accepts reaches `HandedChanged` once, a repeat adding nothing.
The 409 of two hubs of one shortname is asserted in viewcli's tier1 hub-listing test over real hubs, so this test holds no row of its own for it.
It adds under 0.5 seconds to one tier0 run.
The handler follows `internal/boardserve/server.go`'s checks, which it does not import.

**ImpactSummary:** Adds the handler and its embedded assets inside the new package; only hubview's own doc.go changes, and no code outside hubview calls it yet.
