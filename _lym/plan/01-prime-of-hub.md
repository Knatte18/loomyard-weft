# Card 1 — prime-of-hub

**Create:**
- `plan:internal/hubgeom#PrimeOfHub` -> `func PrimeOfHub(hub string) (*lymcwd.Location, error)`

**Edit:**
- `internal/machinecli#hubSetupNeeds`
- `internal/machinecli#hubReferences`
- `internal/machinecli#productionDeps`
- `internal/hubgeom/doc.go`

**Delete:**
- `internal/machinecli#primeOfHub`

**Uses:**
- `internal/machinecli/doc.go`
- `internal/lymcwd#ResolveWorktree`
- `internal/fabricengine#PrimeName`

**Intent:** Move the prime resolver of a hub path from `internal/machinecli/forget.go` into `internal/hubgeom`, exported as `PrimeOfHub`, so `machinecli` and the new `viewcli` call one resolver (D3).
The body moves unchanged: it reads the hub directory, skips the Bolt checkout (`fabriclayout.BoltDirName`) and every non-directory,
resolves each child through `lymcwd.ResolveWorktree`, takes the prime's name from `fabricengine.PrimeName` and returns `lymcwd.NamedWorktree(hub, primeName)`.
Its error for a hub where no worktree resolves stays word for word, since the hub view shows it as a recorded hub's one-line cause.
`hubgeom` already imports `lymcwd`, `fabricengine` and `fabriclayout`, and neither imports `hubgeom`, so no cycle forms.
The three callers, `hubSetupNeeds` in `setup.go`, `hubReferences` in `forget.go` and the `hubStart` closure in `productionDeps` in `cli.go`, call `hubgeom.PrimeOfHub`;
`machinecli` already imports `hubgeom`.
`internal/hubgeom/doc.go` gains one line naming `PrimeOfHub` as the resolver from a hub path to its prime's location, which the hub-wide verbs share,
and its line that the tellers do I/O only for Board and run state is narrowed to the tellers, saying `PrimeOfHub` is no teller and reads the hub directory and its worktrees.
This is a pure move: no test names `primeOfHub`, and the hub view's tier1 hub-listing test reaches `PrimeOfHub` once `viewcli` calls it.

**ImpactSummary:** Three machinecli callers switch to the moved resolver; behaviour and error text are unchanged, and hubgeom gains one exported function with no new imports.
