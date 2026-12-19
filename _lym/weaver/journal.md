## Batch 01-langtable-tent-block, attempt 1

The tent settings are data only: `Row.Tent.Settings` is read by no consumer yet.
`AgentCachePlaceholder` is allowed only as a value's first path component, and `~/` values are unresolved in the table.
In a YAML flow sequence a value holding `{...}` must be quoted.

Reads:
- `internal/langtable/tent.go`: `Tent`, `AgentCachePlaceholder` and the parse of a row's tent block
- `internal/langtable/languages.yaml`: each row's `tent.settings`, beside its plan and farm blocks

## Batch 02-agent-cache-policy, attempt 1

`ensureBeneath` in `internal/tenting/agentcache.go` is the link-checking creation; `createHubAgentCache` there names and makes a hub's cache.
`grantsSections` no longer reads `env.set`.
Every policy a test stages for a tented start that resolves must declare `agent_cache`.
`quietTentSockets` fills `tenterSeams.home`; `tenter_test.go` has `cacheOnly`, `agentCacheToken`, `fillAgentCache` and `agentCacheOf`.
The farm machine septim lacks the Landlock ABI tenter needs:
the edited tier2 broker test skips there, and passed with `lym gate test --tier 2 --host local`.

Reads:
- `internal/tenting/agentcache.go`: PlaceholderAgentCache, ErrNeedsOperator, AgentCacheDir, CreateAgentCache, ensureBeneath
- `internal/tenting/tenting.go` lines 345-485: ForAgent and forAgent: the order of refusals and placeholder filling
- `internal/shuttleengine/tenter.go` lines 85-185: AgentConfinement and codeRunConfinement
- `internal/shuttleengine/tenter.go` lines 640-685: createGoCachesAhead

## Batch 03-operator-refusals, attempt 1

A start tenter refuses now gets its way forward from the refusal's text (`refusedStart`), and `tenting.ErrNeedsOperator` resolution errors carry `RefusalOperatorApproval`.
In `docs/overview.md`, the sentence "An approved policy whose approval had a layer the machine lacks now ..." is about the host git policy, whose way forward names no `shuttle.tenting`.
It is unchanged; the two agent-policy layer refusals got a sentence of their own just above it.

Reads:
- `internal/shuttleengine/tenter.go` lines 255-300: refusedStart and markOperatorStep
- `internal/tenting/missinglayer.go`: MissingLayer and RequiredLayerMissing, the readers of tenter's layer refusal lines
- `internal/shuttleengine/tenter_test.go` lines 60-265: TestRunner_StartsSessionsInTenter fixtures and rows
