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

## Batch 04-tent-settings, attempt 1

`Confinement.TentNames` names the tent-set variables of `Env`; only `LineWithEnv` drops a caller entry of such a name, `Argv` does not.
A tented start whose policy declares `agent_cache` now loads the hub's gate config, so a gate config that fails to load fails the start.
The farm machine septim lacks the Landlock ABI; the gate reran the tier1 `TestAgentPolicy_*` tests on this machine.

Reads:
- `internal/tenting/agentcache.go`: CreateAgentCache, createHubAgentCache, tentSettings, ensureBeneath
- `internal/tenting/tenting.go` lines 180-215: Confinement and its fields
- `internal/tenting/paneline.go` lines 20-75: LineWithEnv, the order of the env words

## Batch 05-resolved-path, attempt 1

A launch's tented line now holds a literal PATH (`launchVars` in tenter_test.go); a revival's keeps `"$PATH"` (`tentVars`).
`quietTentSockets` gives the process PATH `/usr/bin`, so a resolved PATH equals the literal.

signature change: internal/shuttleengine#startTentSession: (t *testing.T, cfg Config, tenter string, accounts *scriptedTentAccounts, path func() string) (string, string, string, error) -> (t *testing.T, cfg Config, tenter string, accounts *scriptedTentAccounts, home func() (string, error), path func() string) (string, string, string, error) (the helper already took home, which its callers need to find the agent cache the start made, so path is added beside it)

Reads:
- `internal/shuttleengine/tentaccount.go` lines 180-285: tentPath, sessionPath, revivalPath, codeRunPath and tentConfinement
- `internal/tenting/paneline.go` lines 20-85: LineWithEnv and how it writes PATH from PathPrefix and OuterPath
- `internal/tenting/resolvedpath.go`: ResolvedPath
- `internal/shuttleengine/tenter_test.go` lines 751-1100: TestTentAccount, the expected-line helpers and startTentSession

## Batch 06-npmrc-probe, attempt 1

A check start now probes `tenting.NodeConfigFiles(home)` after the credential paths, home from `tenterSeams.userHome`.
A readable one refuses with `nodeConfigRefusal`, marked RefusalOperatorApproval.

Reads:
- `internal/shuttleengine/tenter.go` lines 180-275: checkStart and nodeConfigRefusal
- `internal/tenting/readprobe.go`: NodeConfigFiles and the read probe's targets

## Batch 07-codex-agent-cache-root, attempt 2

A confined Codex launch in a hub adds the hub's agent cache to its writable roots, once the directory exists.
The guard `TestEnforcement_BoltDirNameDeclaredOnce` refuses a literal `_bolt` in a test; use `lymdirs.BoltDirName`.
The batch's gate calls ran no `cmd/lym` test by name, so `TestResearchPreamble_*` is for the plan-level verify to confirm.

Reads:
- `internal/shuttleengine/codexengine/codexengine.go` lines 340-445: OpenLaunch and readyHome: how a Codex launch's writable roots are assembled
