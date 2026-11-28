```yaml
lens: code-correctness
outcome: reported
```

Code-correctness lens: I traced each function and branch the diff adds or changes with concrete inputs.

**Per-function list**

- `batcher.Named` (internal/batcher/config.go:142-160)
  - Name `""` → identity: correct.
  - Name `"identity"` with `profiles: {}` → identity: correct.
  - A configured profile named identity wins: correct.
  - Name `"nope"` → the refusal names the chooser and `batcher.profiles`, and is marked invalid: correct.
  - `loadConfig` failing on bad YAML → returned unchanged: correct.
- `batcher.LoadProfiles` (config.go:165-179)
  - Template only → three profiles built: correct.
  - An operator profile of kind `bogus` → refused in sorted order: correct.
  - `active: cautious` → `loadConfig` refuses before any profile is built: correct.
- `loadConfig`/`layerOrigins` (config.go:192-259)
  - `active: ""` → the `yaml.Node` is a scalar, so `IsZero` is false and the key is refused: correct.
  - `active:` (null) → yaml.v3 sets a `yaml.Node` target before it handles null, so the key is refused: correct.
  - Active set in both the worktree and local layers → the highest (local) is named: correct.
  - `&amp;layer` is safe under go 1.26 per-iteration loop variables: correct.
  - A file with `profiles: []` → refused with an unmarshal error: correct.
- `retiredKeyError`/`retiredActiveError`/`retiredProfileKeyError` (config.go:53-84)
  - Local or worktree layer → "instead…; then delete … or run `lym config reconcile --apply`": correct.
  - Configsync's prune does not consult `RetiredKeys` (layers.go uses `retiredCovering` only in ValidateLocal and ValidateMachine), so the named reconcile does remove `active`.
  - Default layer → the default-layer reconcile text: correct.
  - Operator profile → hand delete only: correct.
- `RetireActive` (internal/batcher/reinterpret.go)
  - `active: wide` beside profiles → key removed, line reported: correct.
  - No key, or an empty file → unchanged: correct.
  - Unparsable file → error: correct.
  - `active: [a, b]` → `held` is `""`, so the line says `which named ""`: misreported (F4).
- Run-settings refusal via `RetiredWayForward` → `key "batcher.active" is retired; way forward: name each…` (internal/configreg/runsettings.go:89-96): correct.
- loomcli preflight closure (internal/loomcli/wiring.go:826-836)
  - weaver.yaml fails to load (for example a bad `ladder` spec) → error returned through `batcherFailure` as "batchifier did not resolve: … ; way forward: fix batcher.yaml, or the implementer key…": misreported (F1).
  - Bad `weaver.batch_profile` → the chooser is named: correct.
  - Retired active → the retired-key way forward: correct.
- loomcli wire eager `Named` (wiring.go:691)
  - Bad `webster.batch_profile` on a weaver-implementer run → the whole wire fails with no `way forward:` clause; see F3.
- `loomshed.resolveBatchifier` with `profile="no-such-batcher"`, and a cancelled context: correct.
  - A re-step after fixing webster.yaml/weaver.yaml in the same process keeps the stale `deps.Config`, but resume rewires in a new process, so this is acceptable.
- webstercli `wireHub`/`wireStandalone` (internal/webstercli/wiring.go:142, 316)
  - Unknown profile → refusal routed through `configLoadError("batcher.yaml")`; the way forward points at the wrong file (F2).
  - Retired active → the `ErrRetiredKey` branch: correct.
- preflightshed `batcherFailure` with the new way-forward text: correct for batcher errors (the F1 caveat applies).
- weaverengine/websterengine `BatchProfile`: a hub base without the key → template fill (identity, wide): correct.
- Weaver ladder `haiku[medium]`: the haiku alias exists in the modelspec registry and template: correct.
  - I did not check whether the engine accepts an effort setting for haiku.

**Findings**

- **F1 — MEDIUM, design, internal/loomcli/wiring.go:827-830**
  - The preflight batcher check returns a weaver.yaml load failure as a batchifier fault.
  - `batcherFailure` (internal/preflightshed/preflight.go:150-155) then words it "batchifier did not resolve: … way forward: fix batcher.yaml, or the implementer key (webster.batch_profile or weaver.batch_profile)…".
  - That points the operator at the wrong file for, say, a bad `weaver.ladder`.
  - The closure also mixes a wire-time webster snapshot (`websterProfile`, line 825) with a call-time weaver.yaml read.
- **F2 — LOW, design, internal/webstercli/wiring.go:142-144 and 316-318**
  - An unknown `webster.batch_profile` reaches `configLoadError("batcher.yaml", err)`.
  - The `ErrInvalid` branch (wiring.go:407-408) closes with "way forward: fix batcher.yaml under _lym/config".
  - The fault can sit in webster.yaml's `batch_profile`, and the test at internal/webstercli/verbs_test.go:1613 pins that misleading way forward.
- **F3 — LOW, design, internal/loomcli/wiring.go:691-694**
  - The eager `batcher.Named` on webster's profile fails the whole loom wire for a bad `webster.batch_profile`.
  - That includes weaver-implementer runs and status/pause.
  - The error is the bare Named error, with no `way forward:` clause.
  - So the Webster row's Stuck path and Preflight's batcher reason, which do carry ways forward, are never reached for that fault.
- **F4 — NIT, design, internal/batcher/reinterpret.go:49**
  - A non-scalar `active` value (a sequence or mapping) is reported as `which named ""`.
  - The value the operator had set is not carried in the notice.

**Tool calls**

1. `go.mod` go version and the `retiredCovering`/`RetiredKeys` uses in configengine, configsync and yamlengine: needed to confirm the safety of the loop-variable pointer and that the reconcile prune removes the retired `active`. Neither was in the manifest.
