---
format: 5
approved: false
language: go
---

# Plan: Hub view frame: lym view server, trust boundary, hubs and layouts

Build the frame of the hub view: the machine-wide loopback server behind `lym view open` and `lym view serve` (D1 bar its action holds), its trust boundary (D2),
the reading of every hub on the machine (D3 bar other machines' runs), the URLs, layouts and the `view` config module with the Now layout and the hubs panel (D4),
`primeOfHub` moved into `internal/hubgeom`, the glossary line (D17), and the first `docs/hub-view.md` with the overview lines.

## Card Index

1 — prime-of-hub — move machinecli's primeOfHub into hubgeom as PrimeOfHub and call it from machinecli
2 — view-config-module — add the hub-wide view config module with view.layouts and register it
3 — hubview-layouts-panels — start internal/hubview with the hub type, panel interface, hubs panel, layout validation and stylesheet
4 — hubview-server — add the handler: auth, cookie, Host and Origin checks, CSP and headers, URLs, frame, picker and vendored htmx
5 — hubview-lifecycle — add the state file, lock, bind rule, re-exec, idle exit and watch loop
6 — viewcli-hub-list — add viewcli's reading of recorded and handed hubs through hubgeom
7 — viewcli-verbs — add lym view open and serve, mount them, and write docs/hub-view.md
8 — glossary-hub-view — add the hub view line to lym's glossary

## Shared Decisions

### Decision: engine-cli-boundary

- **Decision:** `internal/hubview` takes each hub as a `Hub` value the CLI layer builds: shortname, path, handed mark, the prime's `configengine.Dirs` and a one-line cause.
  `internal/viewcli` resolves primes through `hubgeom.PrimeOfHub` and `fabricengine.ConfigDirs`; the engine never imports `internal/lymcwd`.
- **Rationale:** D3 and PATTERN-cwd-resolution; later parts hand further geometry the same way.
- **Applies to:** cards 3–7

### Decision: reexec-identity

- **Decision:** the re-exec goes through `selfexec`'s `CheckWith`, whose `beforeExec` sets `hubview.ReexecEnv` and closes the listener and lock;
  the re-exec'd `serve` sees the variable, unsets it and keeps the state file's port and token. A fresh serve keeps the port when free and draws a new token.
  A failed exec ends the server, since its listener and lock are already closed; the next `lym view open` starts a fresh one.
- **Rationale:** D1 keeps port and token across a re-exec only; `CheckWith` execs with the environment as it stands after `beforeExec`.
- **Applies to:** cards 5 and 7

### Decision: vendored-htmx

- **Decision:** htmx 2.0.4's `htmx.min.js` is vendored whole from `https://unpkg.com/htmx.org@2.0.4/dist/htmx.min.js` into `internal/hubview/static/`, with its Zero-Clause BSD notice beside it.
  It is the repository's first vendored asset; no Node build step.
- **Rationale:** D2 serves htmx from the server's own origin.
- **Applies to:** card 4

### Decision: tier0-budget

- **Decision:** the new and widened tier0 tests add about 3 seconds to one tier0 run: card 2 under 0.1, card 3 under 0.1, card 4 under 0.5, card 5 under 2, card 7 under 0.2.
  The binary and `hubforge` tests are tier1.
- **Rationale:** the plan tier0 budget is 60 seconds.
- **Applies to:** cards 2–7
