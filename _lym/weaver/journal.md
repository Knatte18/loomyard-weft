## Batch 01-ssh-destination, attempt 1

The SSH destination parser is `sshdest.Parse` / `sshdest.Endpoint` in `lymnet/sshdest`; `lymnet/peerengine` no longer imports `lymnet/farmcore`.
`farmcore` imports the standard library and `lymnet/sshdest` only.

Reads:
- `lymnet/sshdest/sshdest.go`: Endpoint and Parse, the SSH destination parser
- `lymnet/farmcore/peers.go`: peer choice (ChoosePeer) and admission (Admit)
- `pattern/PATTERN-leaf-packages.md` lines 189-205: leaf entries for loomcore, sshdest, farmcore and gatecore
- `docs/overview.md` lines 303-309: the tree of the lymnet module's packages
