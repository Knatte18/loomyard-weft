# Card 22 — module-owner-guard

**Create:**
- `plan:cmd/lym#networkOwnerFindings` -> `func networkOwnerFindings(rel string, fset *token.FileSet, file *ast.File) []string`
- `plan:cmd/lym#TestNetworkModule_EachConcernHasItsOwner` -> `func TestNetworkModule_EachConcernHasItsOwner(t *testing.T)`
- `plan:cmd/lym#allowedNetworkEncoders` -> `var allowedNetworkEncoders = []scankit.Entry{}`

**Edit:**
- `cmd/lym#allowedSpawners`

**After:**
- `2-module-go-mod-guard`
- `4-module-test-main`
- `5-module-records`
- `6-module-spawn`
- `8-module-watch`
- `9-module-tree-store-git`
- `15-peerengine-move`

**Intent:** Hold each base concern of the module to its one owner package, beside the link and bare temp scans, which already do for theirs.

`networkOwnerFindings` reads one production file of the module and returns a line per break, with its position and the owner to use.
It matches a package under the name the file imports it as.
Each owner directory and admitted file, and the walk's root, are built from `scankit.NetworkModuleDir`, never spelled as a literal.

| Concern | Owner | What fails elsewhere in the module |
|---|---|---|
| JSON records | `lymnet/internal/records` | a file that encodes with `encoding/json` and also calls `os.WriteFile`, `os.Create`, `os.CreateTemp`, `os.OpenFile`, `os.Rename` or `records.WriteFile` |
| Locks | `lymnet/internal/filelock` | an import of `github.com/gofrs/flock`, or a call of `syscall.Flock` |
| Temp directories | `lymnet/internal/tempdir` | a call of `os.MkdirTemp` |
| File watches | `lymnet/internal/watch` | an import of `github.com/fsnotify/fsnotify` |
| Process starts | `lymnet/spawn` | a call of `exec.Command`, `exec.CommandContext`, `os.StartProcess` or `syscall.ForkExec` |
| Git | `lymnet/internal/gitstore` | a call of `spawn.Command` with the literal program `git`, or an import under `github.com/go-git/` |

Encoding is `Marshal`, `MarshalIndent` or `NewEncoder`; a file that only decodes passes.
`records.WriteFile` counts because it writes raw bytes and keeps no unknown key.
`allowedNetworkEncoders` admits two files for the JSON row alone, each with its reason, and a stale entry fails the test:

- `lymnet/peerengine/policy.go`, since the policy is derived whole from the peer record at every change and holds no key of its own to keep;
- `lymnet/peerengine/offer.go`, since it encodes an offer token and writes key files, never a record.

The file comment states the bound: the scan sees the static shape in one file,
so JSON encoded in one file and written by another passes, as does a program name held in a variable.
So does a file that takes `spawn.Command`'s unstarted command and runs it itself, unlogged.

The test is `tier0` and adds under 1 second to one `tier0` run.
One subtest is a table of parsed sources: one failing source per kind of break, the same source inside its owner, and a file that decodes JSON and writes a tar.
The other walks `lymnet` with a floor of 20 production files.
It carries `//lym:guard` and `//lym:only darn-guards finalize`, as the other whole-tree guards of `cmd/lym` do.
The table's sources name the banned spawn calls as text, which the tier purity scan reads in strings too,
so `allowedSpawners` gains an entry for the test's file, as its sibling guards have.

**ImpactSummary:** One new guard over the module's files; the tier purity scan admits one more file that only parses its spawn calls.
