```yaml
lens: guard-reach
outcome: reported
```

Task: guard-reach lens over the plan. For each guard, refusal or branch a card adds, I checked whether its state can occur and whether the guarded site recurs unguarded.

**BLOCKING: card 22 (`TestNetworkModule_EachConcernHasItsOwner`).**
- The test purity guard reaches the new test file, and no card admits it.
- Its `tier0` table holds failing sources with `exec.Command`, `exec.CommandContext` and, after card 21, `spawn.Command`. `firstBannedToken` matches raw text, string literals included, and fails any `tier0` file not in `allowedSpawners`. Every sibling scan test has an entry there.
- Card 22 does not edit `cmd/lym#allowedSpawners`, so `TestTierPurity_UntaggedTestsSpawnNothing` fails at `darn-guards` and `finalize`.
- Evidence: `cmd/lym#bannedTokens`, `cmd/lym#allowedSpawners`, and the `bannedTokens` comment "Comment and string-literal mentions trip the guard too".

**BLOCKING: card 4 (`lymnet/internal/tempdir#TestMain`, `#TestRunDirectories`).** (Outside the lens, but it breaks the build.)
- The "every test package calls the test main" guard cannot be met by this package as planned.
- Both tests are declared in package `tempdir`, and their `TestMain` must call `testmain.Main`. `testmain` imports `tempdir` for `NewRun`, so Go refuses the import cycle in the test build.
- The tests need the unit `lymnet/internal/tempdir_test`, with `openRoot`, `sweep` and `removeTree` exposed through an in-package support file, as the card does for `testmain.Run`.
- Evidence: card 4's handles, and its text "`NewRun` creates a locked run directory … which is the test main".

**MEDIUM: card 2 against cards 8 and 15, and the `versions-and-go-sum` decision.**
- The version guard fires on what the prescribed `go mod tidy` writes.
- fsnotify v1.9.0 requires `golang.org/x/sys v0.13.0`, and x/crypto v0.50.0 requires `golang.org/x/sys v0.43.0`. Lym requires v0.45.0. A plain tidy writes the lower version as `// indirect`, and `networkModuleFailures` refuses it.
- The guard watches `lymnet/go.mod`, so it runs in those cards' own gates.
- No card says to raise `golang.org/x/sys` to lym's version, or whether indirect lines count.
- Evidence: `fsnotify/@v/v1.9.0.mod`, `crypto/@v/v0.50.0.mod`, `go.mod` (`golang.org/x/sys v0.45.0`).

**MEDIUM: card 17 (`deriveTargetSet`).**
- The branch for a `NestedModules` error is not stated.
- A `go.mod` that does not parse can occur there: `deriveTargetSet` only stats the file before it lists packages. Today that state becomes `go list failed` and a whole fallback.
- Card 17 makes it an error of `NestedModules` and covers only "a nested module that cannot be listed". Returned as an error, it would turn a whole run into the refusal "cannot derive the scope of the diff", before card 18's stderr line for the same state is reached.
- Evidence: `internal/impactset#deriveTargetSet`; `internal/gatecli#goPackagesScope`, the error return after `derive`.

**MEDIUM: card 22, JSON row.**
- The guarded site recurs on an unguarded path through the owner itself.
- `records.WriteFile` is public to the module and writes raw bytes. A file that encodes with `encoding/json` and calls it rewrites a record without keeping unknown keys, and the scan passes it.
- After card 15 `lymnet/peerengine/policy.go` has exactly this shape (`MarshalIndent` then `records.WriteFile`). It is visible in one file, so the card's stated bound ("encoded in one file and written by another") does not cover it.
- D4's criterion asks for a failure on a file that rewrites a JSON record outside the owner. The scan could flag this shape, with `policy.go` admitted by a reason.
- Evidence: `internal/peerengine#writePolicy`, `internal/peerengine#policyText`.

**LOW: card 18 (`splitNestedTargets`).**
- An absolute path into a nested module is not split.
- The gate accepts absolute directory targets (`isDirectoryTarget`, `rerootTarget`). The split handles only spellings from the worktree root or the tier's `dir`, and its signature takes no root.
- `lym gate test <abs>/lymnet/farmcore` therefore still runs in the root module, where `go` refuses it.
- Evidence: `internal/gatecli#rerootTarget`, `internal/gatecli#isDirectoryTarget`.

**LOW: card 3 (`testMainKitOf`'s `kitDir` for the module).**
- The branch that accepts an unqualified `Main` call in the kit's own directory has no real state for the module. Card 4 puts that package's tests in `testmain_test`, which calls `testmain.Main` qualified.
- Evidence: `cmd/lym#declaresTestMain`, the `*ast.Ident` case; card 4's `lymnet/testkit/testmain_test#TestMain`.

**LOW: card 4 (`killLeftovers`).**
- The match "names the directory" can also hold for another binary's process.
- `os.MkdirTemp` draws digits of varying length, so `r12` can be a prefix of a live `r123`. `tmuxkit` uses fixed-length names and a separator check for the cwd and executable. The card states no boundary, so a match could kill a parallel package's process.
- Evidence: `internal/testkit/tmuxkit#underDir`, `#referencesDir`; `internal/lymtemp#randomRunName`.

**Per guard**

| Guard | Reachable |
|---|---|
| Card 1, malformed selection | yes |
| Card 2, each break | yes; the version row also fires on tidy's own output |
| Card 3, owner exemptions | yes, except the module's unqualified-call branch |
| Card 4, positional argument, root mode, held or fresh directory, leftovers | yes |
| Card 4, empty base in `tempdir.Make` | wiring guard, not reachable from lym |
| Card 5, undecodable file, missing lock directory | yes |
| Card 7, occupied link path | no caller yet, as the card states |
| Card 17, nested `go.sum` change, unlistable module | yes |
| Card 18, unparsable `go.mod` | yes on a whole run; on a diff scope it depends on card 17 |
| Card 19, base without a nested whole pass | yes |
| Card 20, unparsable `go.mod` | yes, through `WorktreeDependencies` in `farmchoice.go:577` |
| Card 21, kit import and spawn rules | yes |
| Card 22, each row | yes; the JSON row can be bypassed as above |
| Card 24, 1001-line module file | yes |

**Tool calls**
- Read the cached `.mod` files of fsnotify v1.9.0, x/crypto v0.50.0 and flock v0.8.1. My context held only their version numbers, not their own requirements.
- Grepped the callers of `WorktreeDependencies` and read `dependencyCause` in `internal/gatecli/farmchoice.go`. My context did not show how card 20's error reaches a call.
