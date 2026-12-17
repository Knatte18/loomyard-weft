## Batch 01-ssh-destination, attempt 1

The SSH destination parser is `sshdest.Parse` / `sshdest.Endpoint` in `lymnet/sshdest`; `lymnet/peerengine` no longer imports `lymnet/farmcore`.
`farmcore` imports the standard library and `lymnet/sshdest` only.

Reads:
- `lymnet/sshdest/sshdest.go`: Endpoint and Parse, the SSH destination parser
- `lymnet/farmcore/peers.go`: peer choice (ChoosePeer) and admission (Admit)
- `pattern/PATTERN-leaf-packages.md` lines 189-205: leaf entries for loomcore, sshdest, farmcore and gatecore
- `docs/overview.md` lines 303-309: the tree of the lymnet module's packages

## Batch 02-spawn-lifecycle, attempt 1

`lymnet/spawn` now has Start, Wait, Output, Reap, Detach, StartTime and AdoptChildren beside Run; start a process only through these.
`lymnet/internal/gitstore` has InitEmpty, TakePack, CheckOutTree and VersionLine; CheckOutTree takes absolute `dir` and `indexFile`.
A card gate does not run `TestTierPurity_UntaggedTestsSpawnNothing` after an edit of `bannedTokens`; run it by name with `--tier 0 ./cmd/lym`.

Reads:
- `lymnet/spawn/spawn.go`: Command, Run, Output, Start, Wait, Reap, IsBusy and SetLog
- `lymnet/spawn/children_linux.go`: Detach, StartTime and AdoptChildren
- `lymnet/internal/gitstore/gitstore.go`: Run, the unexported run with extra environment entries, and environ
- `lymnet/internal/gitstore/store.go`: InitEmpty, TakePack, CheckOutTree and VersionLine
- `cmd/lym/tierpurity_test.go` lines 85-110: bannedTokens, the names a tier0 test file may not contain
- `cmd/lym/networkowner_test.go` lines 24-65: the owner directory of each concern of the network module and the calls only it may make
