# Card 5 — open-at-a-layout

**Edit:**
- `internal/hubview#WriteLauncher` -> `func WriteLauncher(paths StatePaths, st State, shortname, layout string) (string, error)`
- `internal/hubview#Server.serveAuth`
- `internal/hubview#refuseLayout`
- `internal/hubview#Server.serveLayout`
- `internal/hubview#Server.serveStylesheet`
- `internal/hubview_test#TestRun`
- `internal/hubview_test#TestServer`
- `internal/viewcli#openDeps`
- `internal/viewcli#openCommand`
- `internal/viewcli#runOpen`
- `internal/hubview/doc.go`
- `internal/viewcli/doc.go`
- `docs/hub-view.md`

**Create:**
- `plan:internal/viewcli#Open` -> `func Open(ctx context.Context, layout, devDir string) (map[string]any, error)`

**Uses:**
- `internal/viewcli#resolveOpenDeps`
- `internal/hubview#layoutPageURL`

**Intent:** Let an open name the layout the browser lands on, so `lym board open` can reach the Board layout.

`WriteLauncher` takes the layout's URL segment and adds `&layout=<segment>` to the `/auth` address; an empty one adds nothing.
`serveAuth` sends the page on to `layoutPageURL` when the query names a layout, and to the hub as today when it does not.
The address is built with the hub's and the layout's names escaped, so a name leads to no other origin.

`Open` is the body of `lym view open` after its refusals: it resolves the deps, sets the dev directory and the layout, and runs `runOpen`.
It returns the fields of the verb's envelope, `address`, `launcher` and `started`.
`openCommand` calls it with no layout, so its output stays.
`openDeps` gains `Layout`.

`refuseLayout` is what a hub whose own `view.layouts` lacks the asked layout answers.
It keeps naming the hub's first layout and adds that `lym config view` from the prime adds one,
with the key spelled through `configengine.KeyName`.
It takes the server's dev directory, which its two callers, `serveLayout` and `serveStylesheet`, pass, since both reach it in dev mode too:
there it names the dev directory's layouts file, as `loadLayouts` does, and `lym config view` from the prime otherwise.

Tests, both `tier0`: `TestServer`'s auth row gains a layout and checks the page's `lym-next` address,
and `TestRun`'s launcher check passes an empty layout and keeps its expected address.
They add no measurable time.

**ImpactSummary:** `WriteLauncher` has two callers, `runOpen` and `TestRun`; `lym view open` behaves as before.
