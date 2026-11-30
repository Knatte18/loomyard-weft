# Card 3 — gate-farm-keys

**Create:**
- `plan:internal/gateslot#FarmConfig` -> `type FarmConfig struct`
- `plan:internal/gateslot#FarmEnabledKey` -> `const FarmEnabledKey = "farm.enabled"`
- `plan:internal/gateslot#FarmListenKey` -> `const FarmListenKey = "farm.listen"`

**Edit:**
- `internal/gateslot#ConfigSpec`
- `internal/gateslot#Config`
- `internal/gateslot#configFile`
- `internal/gateslot#decodeConfig`
- `internal/gateslot/template.yaml`
- `internal/gateslot/doc.go`
- `internal/gateslot#TestLoadConfig`
- `internal/configreg#TestModules_EveryTemplateKeyClassified`

**Extends:**
- `docs/overview.md`

**Intent:** Add D6's two keys to the gate module.
`template.yaml` gains a `farm` mapping with `enabled: false` and `listen: ""`, each with a comment saying what it does:
`gate.farm.enabled` lets the hub send tier runs to a farm, and `gate.farm.listen` is this machine's listener address, which `lym gate farm pair` writes.
`ConfigSpec`'s `Categories` classify `farm.enabled` as `configengine.CategoryGuard`, so it lives in the hub file alone, and `farm.listen` as `configengine.CategoryMachine`, so only the machine layer holds it.
`Config` gains `Farm FarmConfig`, holding `Enabled bool` and `Listen string`, decoded through `configFile` and `decodeConfig`.
`decodeConfig` refuses a non-empty `farm.listen` that `net.SplitHostPort` cannot split or whose port is not a number from 1 to 65535.
The refusal names the key in full and, as its way forward, `lym config gate --layer machine --unset farm.listen` from the prime, after which `lym gate farm pair` writes a fresh address;
it never names pair alone, since pair loads the same config and meets the same refusal.
`FarmEnabledKey` and `FarmListenKey` are the paths every message passes to the key-name helper, so `gatecli` and `farmlisten` render `gate.farm.enabled` and `gate.farm.listen` from them.
`doc.go`'s Config section lists the two keys and their layers, and `docs/overview.md`'s machine-key examples name `gate.farm.listen`.

Tests: `TestLoadConfig`'s main table gains a row for a hub file setting `farm.enabled: true`, decoded as true.
Its machine-file sub-table gains a `wantListen` field, checked against the decoded `Farm.Listen` when no error is wanted, and rows for a machine `farm.listen` of `0.0.0.0:41234` (decoded as written) and of `0.0.0.0`, `host:70000`, `host:http` and `host:0`, each refused naming `gate.farm.listen` and the `--unset` way forward.
The template's zero values equal `Config`'s zero `Farm`, so `templateDefaults` needs no row.
`TestModules_EveryTemplateKeyClassified` adds `farm.listen` to gate's machine keys and `farm.enabled` to its local-denied keys.
The rows add under 0.1 s to one tier0 run.

**ImpactSummary:** Two new gate keys and their decode; existing hub files decode unchanged since both keys default to zero, and only the configreg classification test pins the key lists.
