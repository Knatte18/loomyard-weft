# Add `lym view`, a loopback server showing every hub in the browser

The hub view puts every hub of the machine on pages in the browser, so one tab shows them all.
This is its frame: the server, its trust boundary, the URLs and configurable layouts, and one panel, `hubs`,
which lists each live hub with its name and path, plus the cause when it cannot be read.

- `lym view open`, run from a hub's worktree, starts the server when none runs, hands it the hub and opens the browser.
- `lym view serve` is the detached server, one per machine and user.
  It re-execs onto a replaced binary with the same port and token, and exits after 30 idle minutes.
- Both verbs are refused in a run agent's session.
- A new hub-wide config module `view` holds `view.layouts`; a hub with no `view.yaml` gets the shipped `Now` layout.
- `primeOfHub` moves from `internal/machinecli` to `hubgeom.PrimeOfHub`, shared with the new `internal/viewcli`.

`docs/hub-view.md` describes the server, URLs, layouts and panels, and the glossary gains **hub view**.

## Design decisions

- **Engine and CLI split.**
  `internal/viewcli` resolves each hub's prime and hands `internal/hubview` plain values,
  so the engine never imports `lymcwd`.
- **Trust boundary.**
  The server answers only `127.0.0.1:<port>`.
  `/auth` trades the token for an `HttpOnly`, `SameSite=Strict` cookie on a 200 page, not a redirect,
  because a navigation started by a `file://` page would not carry the cookie.
  Every POST needs the server's own Origin.
  The CSP admits no inline script or style, which is why tiles are placed by a generated stylesheet.
- **Accepted gap.**
  Browsers send a `127.0.0.1` cookie to every port,
  so a loopback listener the operator's browser visits receives the token and can act as the operator.
  So can a process of the same user that reads the owner-only state file or the browser history,
  where the token arrives through the `/auth` URL; an untented run agent is such a process.
- **State file.**
  A new server draws a new token and keeps the previous port when free.
  It keeps the handed hub paths that still resolve.
  The dev-mode fields are read and preserved, but nothing sets them yet.
- **Sandbox coverage.**
  `view` is added to the excluded modules, because its verbs start a machine-wide server and a browser.

## Not in this change

No page renders any run, and the `hubs` panel shows no counts or run lines.
No page has write actions beyond `open` handing over a hub path,
so nothing holds the re-exec or the idle exit for work in flight.

## To check by hand

- No test runs the pages in a real browser.
  Run `lym view open` and check that the launcher reaches the `Now` layout, the panel loads and refreshes,
  and the filter links work.
  With the server stopped, the page should show the line naming `lym view open`.
- No test replaces the binary under a running server or drives `open` while one re-execs or exits.
  The tests cover a failed re-exec and a later start that keeps the token.
- The Windows opener and the owner-only ACL on the state and launcher files have not been run.
- Layout names that give no URL segment, or repeat one, are refused by `validateLayoutName`
  in `internal/hubview/layout.go`, and `internal/hubview/pages.go` shows the refusal.
  Check that the refusal reaches the reader:
  the page of a layout that opens lists all of them,
  but when every name is refused, `/h/<shortname>` shows only the first layout's refusal.

## Merge danger

**Door:** two-way
**Blast radius:** view
