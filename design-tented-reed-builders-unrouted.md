# Inline reed builders a tented verb may still reach

`tented-reed-builders-unrouted` · Task · enhancement, reed, shuttle, loom, orch, batten, tender, slack, cwd

Depends on: [`tented-verbs-via-broker`](design-tented-verbs-via-broker.md), [`piecer-verdict-yaml-unread`](design-piecer-verdict-yaml-unread.md)

A tented verb that reaches an inline reed builder no card routed fails there on the refused socket grant of the tent check, instead of refusing with the host shell as the way forward.
The sites come from `grep -rn "reedengine.New(\|shuttleengine.NewRunner(\|creelcli.HubStrands(" internal --include=*.go`, less the sites the tented-verbs-via-broker task routes.
Each should either build through `shuttleengines.Access` or refuse inside a tent, naming the host shell.

Inside the packages that task changes, with no card routing them:

- `internal/areacli/inside.go:271`, `lym area boot-session`.
- `internal/loomcli/wiring.go:707` and `:712`, loom's `wire`, whose in-process reed and runner serve armed verbs such as `lym loom run`'s `loomPreRun` (`internal/loomcli/arm.go:588`).
- `orchcli.BeamUp` and `orchcli.BeamDown`, which reach `internal/orchcli/cli.go:273` through `wireCLI` alone; only `commandOf`'s verbs are routed.
  Their callers are `internal/battencli/cancelcmd.go:433`, `internal/loomcli/pawlwiring.go:131` and `:230`, `internal/beamcli/cli.go:428` and `:533`, `internal/adoptcli/deps.go:143` and `internal/adoptcli/holdcheck.go:342`.

Outside those packages:

- `internal/tendercli/deps.go:422`.
- `internal/pairteardown/cancel.go:272` and `internal/pairteardown/reedsession.go:76`.
- `internal/adoptcli/check.go:486`.
- `internal/hubgeom/spawnorder.go:113`.
- `internal/slackcli/wiring.go:206`, through `creelcli.HubStrands`.
- `internal/beamcli/hubstop.go:66`, through `reedcli.DownReport`.
- Batten's arm in `internal/battencli/wire.go` (`:118`, `:1008`, `:1319`, `:1375-1385`, `:1661`), which the dobby drives on the host.
