# Card 2 — farm-peers-key

**Create:**
- `plan:internal/gateslot#FarmPeersKey` -> `const FarmPeersKey = "farm.peers"`

**Edit:**
- `internal/gateslot#FarmConfig`
- `internal/gateslot#farmFile`
- `internal/gateslot#ConfigSpec`
- `internal/gateslot#LoadConfig`
- `internal/gateslot#TestLoadConfig`

**Extends:**
- `internal/gateslot/template.yaml`
- `internal/gateslot/doc.go`

**Intent:**
D3's new key `gate.farm.peers`: the peer machine names the hub's code may go to, in preference order.
`FarmConfig` and `farmFile` gain `Peers []string` (`peers`); `ConfigSpec` gives `FarmPeersKey` `configengine.CategoryMachine`, so it takes a machine override as `gate.farm.ssh` does.
`LoadConfig` copies it and refuses an entry that is empty, holds a space or control character, or is listed twice, naming the key through `keyName` and unsetting or fixing it as the way forward.
An empty list means the key is unset.
`gate.farm.ssh` keeps its meaning, so no reinterpretation ships (`PATTERN-config-layers`); the key is new, so no move table either.
`template.yaml` adds `peers: []` under `farm` with a comment: the peer machines the hub's runs may go to, in preference order, a machine skipping its own name, set by the operator or the hub orch from the prime and never by a run, taking a machine override.
`doc.go`'s Config section adds `gate.farm.peers` to the keys that take a machine-local override and says what it names.
No card writes the key in any hub's config; the operator or the hub orch sets it from the prime.

`TestLoadConfig` gains rows: a machine `farm.peers` decodes in its order; a listed-twice entry and an entry holding a space are refused naming the key.
The rows add well under a second to one tier0 run.

**ImpactSummary:** one new field on FarmConfig read by no existing code; the template and doc gain a line each; existing config files load unchanged.
