# Hub view frame: lym view server, trust boundary, hubs and layouts

`hub-view-frame` · Task · feature, config, cwd, heddle, docs

Decision record: [Sketch](decision-hub-view-frame.md)

Depends on: [`triage-intake-note-quiet`](design-triage-intake-note-quiet.md)

Filed from the Sketch `hub-view`.

Takes: The record's D1 bar the hold of the re-exec and the idle exit on actions in flight, the closing 409 and the named process id of a hung autonomy child, which hub-view-actions builds: here the cobra subtree lym view with open and serve, the single-instance lock, the owner-only state file with pid, token, its own port, every dev-mode port and the handed hub paths with their dev marks (read and kept across a fresh serve as D1 says, written by this part with no dev mode yet), the bind rule, the re-exec onto a replaced binary through internal/selfexec keeping port and token, the idle exit, the watch loop under PATTERN-daemon-wakeups and its listing with the other unbounded waits, the served script's lym view open mark, the run-agent refusal of both verbs, and the logged spawn named by selfexec.LymBinary. D2 whole: the launcher page, /auth, the cookie, Host and Origin checks, the response headers and CSP, the per-layout stylesheet route, vendored htmx 2 with its htmx-config meta tag. D3 bar the rendering of a run another machine owns, which hub-view-actions builds: the hub list from hubregistry's Live read and the paths handed through POST /hubs, primeOfHub moved from internal/machinecli/forget.go into internal/hubgeom and called by machinecli and viewcli, the engine handed the prime's location and never importing lymcwd, the one-line cause of a hub that cannot be read. D4 whole: /h/<shortname>/l/<layout>, the redirect of /, the header's layout tabs and hub picker, the two-hubs-one-shortname refusal, the hub-wide config module view with key view.layouts whose template ships the Now layout, per-request validation, a panel as one template and handler refreshing every five seconds, filters through hx-push-url. The hubs panel is built here as D3 needs it, one block per live hub with its name, path and cause; D5's counts, run lines and inbox count come in hub-view-now. D17: the glossary line. Writes the first docs/hub-view.md and adds internal/hubview and internal/viewcli to docs/overview.md, steps of D18 that hub-view-board-cost completes.
Delivers: lym view open and lym view serve; a machine-wide loopback server with lock, state file, re-exec and idle exit under a new lymdirs directory; the auth flow, request checks, headers and CSP; the Now layout with the hubs panel listing every live hub; the view config module registered in configreg; primeOfHub in hubgeom; the glossary line; docs/hub-view.md and the overview lines.
Exports: hubview's server Run and its state-file read: called by viewcli's serve and open in this part. hubgeom's moved primeOfHub: called by machinecli's forget, setup and cli and by viewcli in this part. The view config module's LoadConfig, ConfigTemplate and ConfigSpec in internal/viewconfig (new), modelled on hibernateconfig: called by configreg's module list and by hubview's layout read in this part. The lymdirs name of the view's state directory: read by viewcli and hubview in this part. The panel interface, a template and handler handed its tile size: implemented by the hubs panel in this part.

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
