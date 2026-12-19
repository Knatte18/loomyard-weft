## Batch 01-langtable-tent-block, attempt 1

The tent settings are data only: `Row.Tent.Settings` is read by no consumer yet.
`AgentCachePlaceholder` is allowed only as a value's first path component, and `~/` values are unresolved in the table.
In a YAML flow sequence a value holding `{...}` must be quoted.

Reads:
- `internal/langtable/tent.go`: `Tent`, `AgentCachePlaceholder` and the parse of a row's tent block
- `internal/langtable/languages.yaml`: each row's `tent.settings`, beside its plan and farm blocks
