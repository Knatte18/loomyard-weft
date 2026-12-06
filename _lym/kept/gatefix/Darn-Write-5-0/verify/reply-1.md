Fixed: `TestEnforcement_FabricVocabulary/tree-scan` flagged `internal/areacli/show.go` for importing `internal/weftname` outside its owner set.

`describeSession` now builds its worktree through `lymcwd.NamedWorktree` and its records sibling through `fabricengine.RecordsWorktree`, the way `sessionPlaces` does, so the import is gone.
My first attempt used a `lymcwd.Location` literal, which `TestEnforcement_LocationLiterals` rejected. The second commit replaced it.

`lym gate test --gate darn-write` now passes: tier1 and guard tier0 are both green.
Nothing was left unfixed.
