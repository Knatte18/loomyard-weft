```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (F1 and F2) through the fix-proposal lens.

**[MEDIUM] F2: the widened kinds put code in the wrong concerns, and the added "keeps running" sentence turns a kind into an exemption label**

Changed text:
- D3's gate extras `go` sub-bullet, which adds `budget.go`, `gomodule.go`, `modulePathOf` and `cardtiers.go`.
- D3's new sentence: "A file a kind covers keeps running where it runs today (D5): the kind names which code is that language's, not when the code runs."

Summary: the gate extras concern doesn't select the code the proposal assigns to it. That code runs from the scope, red-first and failure-report paths, some of them in every hub. Labelling it a kind implementation exempts it from D6's scan, but no row ever gates it.

Evidence:
- `tagTiers` (cardtiers.go) is called from scope derivation at `internal/gatecli/scope.go:301`, in the go-packages scope branch, and `withEditedTiers` from `scope.go:330`. Both belong to the scope kind's concern, not gate extras.
- `goModuleOf` (gomodule.go) is called from `internal/gatecli/redfirst.go:176`, which is the `go-overlay` red-first kind.
- `modulePathOf` is called from `internal/gatecli/failurereport.go:104`, `internal/gatecli/tierrun.go:1012` and `internal/gatecli/budget.go:338`. `owningPackageDir` in `budget.go:429` climbs to the nearest directory holding a `.go` file whatever the hub's language. Nothing ties these paths to a row's gate extras kind.
- D3 says "a row names one kind per concern; each concern has one registry, keyed by kind". Code reached outside any registry doesn't implement a kind in that sense. The new sentence redefines "kind" just for these files.
- This works against D6's rationale, "so the next language cannot be added by an extension branch in a caller". `failurereport.go` and `budget.go` keep unconditioned Go-literal branches that run in a dotnet or python hub, and now the scan exempts them.

Concrete case: a plan writer puts `budget.go`'s Go package reads behind the gate extras `go` registry entry. Either the budget's package attribution stops in a `none` or `dotnet` hub, which changes behaviour and breaks D5. Or it keeps running unconditionally, as the new sentence demands, and then it isn't registry code.

Sounder route: assign each file to the concern whose caller reaches it:
- `cardtiers.go` to the `go-packages` scope kind.
- `goModuleOf` to the `go-overlay` red-first kind.
- For the every-hub sites (`modulePathOf` in failurereport, tierrun and budget, and `owningPackageDir`), either give them a D5 reading of the go row's facts, or name them Go tooling in D6's exempt set, with that reason.

**F1: no findings.**
- `internal/shellguard` already imports `internal/gateslot`, and gateslot's scoper moves onto the table. So shellguard would already reach `langtable` transitively, and the direct admission widens nothing new.
- `langtable` imports only the standard library and YAML (D1), so the leaf entry's "never a feature package" holds as stated.

No throwaway repositories created.

Tool calls:
- One grep of gatecli call sites plus two spans of `cardtiers.go`, to find which paths reach the functions the F2 proposal assigns to gate extras. My context showed only their definitions, not their callers.
