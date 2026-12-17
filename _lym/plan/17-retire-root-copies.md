# Card 17 — retire-root-copies

**Delete:**
- `internal/gitrepo#Repo.InitEmpty`
- `internal/gitrepo#Repo.TakePack`
- `internal/gitrepo#Repo.CheckOutTree`
- `internal/gitrepo_test#TestInitEmpty`
- `internal/langtable#Farm.Settings`
- `internal/lymdirs#FarmToolchainDirName`

**Edit:**
- `internal/gitrepo/doc.go`
- `internal/gitrepo_test#checkOutInto`
- `internal/gitrepo_test#TestTreePackCarriesACommitsTreeToAStore`
- `internal/langtable_test#TestParse_AFarmReferenceTakesTheOwnersBlock`

**Uses:**
- `internal/langtable/doc.go`
- `internal/lymdirs/doc.go`

**After:**
- `16-farm-packages-move`

**Intent:** Delete the root module's functions whose last production caller moved into the network module, as `PATTERN-test-only-code` asks.
The guard that finds them runs at upkeep alone, so no gate of this run would name them.

- The farm server was the one caller of `Repo.InitEmpty`, `Repo.TakePack` and `Repo.CheckOutTree`; `lymnet/internal/gitstore` does those acts now.
- It was the one caller of `langtable.Farm.Settings` too, whose work `farmlang.Facts.Settings` does.
  The placeholder names stay in `langtable`, since its parse refuses an unknown one.
- It was the one user of `lymdirs.FarmToolchainDirName`, whose module function is `netdirs.FarmToolchainDirName`.

`grep -rnE '\.(InitEmpty|TakePack|CheckOutTree)\(|lymdirs\.FarmToolchainDirName|Farm\.Settings\(' --include=*.go internal cmd tools` shows the remaining uses, all in the tests below.
`gitexec.VersionLine` stays: `internal/machinesetup` calls it.

What becomes of the tests:

- `TestInitEmpty` goes with its function; `TestGitActsOnTheStoreAlone` of `lymnet/internal/gitstore` holds the exclude file and the empty repository.
- `TestTreePackCarriesACommitsTreeToAStore` (tier1) tests `TreePack` and `PresentTrees`, which the gate side keeps.
  It makes its store with `git init`, writes each pack under the store's `objects/pack` and indexes it with `git index-pack`, through `gitkit`.
  `checkOutInto` lays a tree out with `git read-tree -u --reset` in a clone of the store, and drops its check of the removed index file, which the module's test holds.
  Every other check of the test stays: the files, the executable bit, the link and the size of the second pack.
- `TestParse_AFarmReferenceTakesTheOwnersBlock` compares the parsed `RunSettings` with their spelling in the test's rows, placeholders included, in place of the filled ones.
  `TestRunSettings` of the farm server holds the filling.

`internal/gitrepo/doc.go` drops its lines on the three methods.

**ImpactSummary:** Five functions no program calls go; no production code changes its behaviour.
