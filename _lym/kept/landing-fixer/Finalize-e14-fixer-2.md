verdict: fixed

## Parent changes

## Fixes

- `829d78c33` — fixes `TestRuleset/ContractOf/HostExitsAreEveryVerbOpenInside`: the parent's new `beam-start` supervisor verb serves any caller inside the area, so `hostExits` in `internal/areaengine/contract.go` now lists it with what the supervisor does for it.
