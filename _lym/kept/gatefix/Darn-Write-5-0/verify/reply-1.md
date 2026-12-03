All reported failures are fixed, as are those that showed once the tests could run.
`lym gate test --gate darn-write` exits 0 on the last commit, and no failure is left.

## From the report

- Wrapped comment lines at every site listed: rewritten as one sentence per line (`0574fc5e0`).

## Shown by the later gate runs

- `TestDecodePairing/FieldNames`: the pinned wire names lacked the fields the tree-store commit added under protocol version 6.
  Added `trees`, `base_tree`, `pack_bytes` and `removed` (`442dd2812`).
- `TestGitrepoBoundary_PinnedRunCallSites`: six new `internal/gitrepo` methods ran git without a pin.
  `HeadTree` and `PresentTrees` are local reads go-git can answer, so they now read through it, as `PATTERN-gitrepo-client-boundary` requires.
  `PresentTrees` therefore leaves out any name that is not a full SHA-1 object name, SHA-256 names included.
  Pinned `TreePack`, `WorktreeChanges`, `TakePack` and `CheckOutTree` (`442dd2812`).
- `TestEnforcement_FabricVocabulary`: the comment opening "wildcardHost reports" matched a banned two-word phrase.
  Renamed the function to `bindsEveryInterface` (`442dd2812`).
- `TestServerTrimsItsCachesBeforeAGrantOverTheirBound`: it expected the trim's grant once the first run ended.
  A lease now keeps its slot after a run with a result, so the test releases the first lease before waiting for the grant.
  Its assertions are unchanged (`1a005d9b4`).
