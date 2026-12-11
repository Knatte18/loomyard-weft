# Card 4 — One reed-access seam chooses the broker inside a tent

**Create:**
- `plan:internal/shuttleengines#Reed` -> `type Reed interface`
- `plan:internal/shuttleengines#AccessSpec` -> `type AccessSpec struct`
- `plan:internal/shuttleengines#ReedAccess` -> `type ReedAccess struct`
- `plan:internal/shuttleengines#Access` -> `func Access(spec AccessSpec) (ReedAccess, error)`
- `plan:internal/shuttleengines#TestAccess` -> `func TestAccess(t *testing.T)`

**Edit:**
- `internal/shuttleengines#allowedImports`
- `internal/shuttleengines/doc.go`

**Uses:**
- `internal/shuttleengines#NewForWorktree`
- `internal/shuttleengines#EnvScrub`
- `internal/shuttleengines#KeepWarm`
- `plan:internal/shuttleengine#NewBrokeredRunner`
- `plan:internal/shuttleengine#NewBrokerReed`
- `plan:internal/shuttleengine#Broker`

**After:**
- `2-shuttle-brokered-runner`
- `3-strandbroker-client`

**Intent:**
D6 and D8: each verb that reaches reed takes its reed access through one seam, chosen once by the tent mark.

`AccessSpec` carries what callers build inline today: the reed config and geometry, the shuttle config, the config `Dirs`, the engine `Worktree` (the zero value for a caller that builds through `New`, which `NewForWorktree` then equals), and `Broker func() (shuttleengine.Broker, error)`, the dial a caller passes (`creelcli.BrokerDial`, card 3).
`ReedAccess` answers `Runner`, `Reed` (card's `Reed` interface: `shuttleengine.ReedOps` plus `ResolveStrandGUID`, which both `*reedengine.Engine` and `shuttleengine.BrokerReed` satisfy), `Engines`, and `Engine`, the in-process `*reedengine.Engine`, nil inside a tent.

`Access` builds the engine set through `NewForWorktree`, then:
- outside a tent (`tenting.Inside` false): `reedengine.New` over the reed config, geometry and `EnvScrub`, and `shuttleengine.NewRunner` over it with the geometry's anchor and worktree root, exactly as each caller does today; it never calls the dial;
- inside a tent: it calls the dial once, and answers `NewBrokeredRunner` over the broker with the join cap `KeepWarm` resolves for `LYM_STRAND_NAME`, `NewBrokerReed` over the same broker as `Reed`, and a nil `Engine`, so the verb never resolves a tmux socket.
A nil dial inside a tent is refused naming the caller's missing broker wiring, a fail-loud wiring guard: every production caller passes `creelcli.BrokerDial`.
A dial error is returned as is.
Bound: the tent mark is an environment variable a tented process can clear; such a process takes today's path and fails on the socket grant D7 refuses, so the mark chooses a path and grants none (D6).

`tenting` joins `allowedImports`, since `Access` reads `tenting.Inside`; the package still never imports `internal/lymcwd`.
The header comment of `seam_enforcement_test.go`, which lists what production code here imports, gains the tent mark beside the engine packages, reed's name seam and the agent-name parser.

`TestAccess` (tier0, offline, about 0.05 s, not parallel since it sets `LYM_TENTED`) builds over a temp config:
with `LYM_TENTED` unset, `Access` answers a runner whose `Brokered` is false and a non-nil `Engine`, and its dial is never called;
with `LYM_TENTED` set, it answers a brokered runner, a nil `Engine` and a `Reed` that is a `*shuttleengine.BrokerReed`, having called the dial once, and a dial error comes back as the error.
The choice decides whether a tented verb reaches a socket at all, so it carries both rows.

`doc.go` gains the seam, its two answers and its bound.

**ImpactSummary:** one new entry point and its types in shuttleengines, with tenting added to its import allowlist; no caller uses it yet.
