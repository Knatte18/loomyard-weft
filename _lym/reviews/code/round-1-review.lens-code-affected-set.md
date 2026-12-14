```yaml
lens: code-affected-set
outcome: reported
```

**Lens `code-affected-set`: what the diff forces outside the lines it touches.**

| Change | Set found | Covered? |
|---|---|---|
| `primeOfHub` moved to `hubgeom.PrimeOfHub` | the `machinecli` callers in `cli.go`, `forget.go` and `setup.go`; `hubgeom/doc.go` | yes. The `primeOfHub` in `loomcli` and `beamcli` is unrelated. |
| New `view` config module | `configreg.Modules`, its hub-wide test chain, `configStrictnessDegradingSet`, `PATTERN-config-layers`, the overview tree | yes |
| New `lym view` subtree | `newRoot`, the root `Long` module list, the sandbox exclusion (with its `Loosened-Check` trailer), the `PATTERN-cli-cobra` deviation, the overview, the research preamble and index | yes |
| Watch loop | `unboundedWaitFiles`, `PATTERN-daemon-wakeups` | yes |
| `HubViewDirName` and the state files | `lymdirs/doc.go`, `PATTERN-lym-files` | yes |
| Spawn, re-exec, inherited-child reap, opener (`PATTERN-child-processes`) | spawn logged, reaped, named by `LymBinary` | yes |
| URL scheme `/h/<shortname>/l/<layout>` | `gui/spec.md`, `docs/hub-view.md`, `gui/01-header-inbox.svg` | SVG not covered (F2) |
| Routes and status codes | `docs/hub-view.md`, package docs, tests | doc is incomplete (F3) |
| Literals shared between `hubview` and `viewcli`, and within `hubview` | `PATTERN-code-conventions` | violated (F1) |
| Glossary line | `glossary.md` | yes |
| Declared PATTERN changes, `Pattern-Departure` trailers, stencils | none declared, none present, no stencil changed | n/a |

**Findings**

**F1. BLOCKING, design.** `internal/viewcli/open.go:47`
- **Summary:** names and paths are repeated as literals, against "never a repeated literal" (`pattern/PATTERN-code-conventions.md:11`). `PATTERN.md` makes any violation blocking.
- **Loopback address:** `serverHost = "127.0.0.1"` duplicates `loopbackHost` at `internal/hubview/server.go:25`. `serverOrigin` in `open.go` also rebuilds `Server.origin()`.
- **Form field:** `"path"` is written at `open.go:225` and read at `internal/hubview/server.go:198`. The route `HubsRoute` is exported, but the field name is not a constant.
- **Page URL:** `internal/hubview/hubspanel.go:46` builds `"/h/" + … + "/l/" + …` by hand. `hubURL` in `internal/hubview/pages.go:68` already owns that prefix.

**F2. NIT, consistency.** `docs/design/gui/01-header-inbox.svg:80`
- The sketch comment still says the layout tabs are "plain links to /l/now, /l/runs, /l/board, /l/cost". The diff moved `spec.md` to `/h/<shortname>/l/<layout>`.

**F3. NIT, consistency.** `docs/hub-view.md:75-76`
- The page says a layout that cannot be shown answers 422. An unknown layout, on the page route or the stylesheet route, answers 404 (`refuseLayout` in `internal/hubview/pages.go`), and the page does not say so.

**Considered and not raised:** the new token in `hub-view/state.json` and `launcher.html` sits outside `lym-credentials` (`pattern/PATTERN-tent-exits.md:20-21`). D2 in the decision record accepts that a same-user reader holds it and relies on the tent's lack of loopback access, so I did not raise it against the answer key.

**Tool calls (5 of 6)**
1. Grep for stale `primeOfHub`, `/l/` URLs, config-module lists and state-directory masking: the manifest had not searched outside the diff.
2. Grep of credential and state-directory uses and `PATTERN-tent-exits`: tent treatment of the new token was not in context.
3. Read of the `PATTERN-tent-exits` Credentials section (a slice, offset 14): that background file was not in the manifest.
4. Grep of `PATTERN-lym-files` and `PATTERN-cwd-resolution`: their earlier output was truncated.
5. Read of `PATTERN-code-conventions.md`: its rule text was in the truncated output.

No throwaway repository created.
