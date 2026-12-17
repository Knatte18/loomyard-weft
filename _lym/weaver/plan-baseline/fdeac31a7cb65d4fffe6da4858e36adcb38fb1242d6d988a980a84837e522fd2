# Card 19 — module-layer-guard

**Create:**
- `pattern/PATTERN-network-module.md`
- `plan:cmd/lym#TestNetworkModule_ImportsKeepTheModuleAndItsLayersApart` -> `func TestNetworkModule_ImportsKeepTheModuleAndItsLayersApart(t *testing.T)`
- `plan:cmd/lym#networkLayerPackages` -> `var networkLayerPackages = []string{}`
- `plan:cmd/lym#farmLayerPackages` -> `var farmLayerPackages = []string{}`

**Edit:**
- `PATTERN.md`
- `pattern/PATTERN-test-stand-ins.md`
- `pattern/PATTERN-test-isolation.md`
- `pattern/PATTERN-leaf-packages.md`
- `docs/overview.md`

**Uses:**
- `internal/testkit/scankit#Walk`
- `cmd/lym#TestNetworkModule_GoModKeepsItsBounds`
- `cmd/lym#TestNetworkModule_EachConcernHasItsOwner`
- `plan:cmd/lym#TestFarmLanguageFacts_MatchTheShippedTable`
- `plan:cmd/lym#TestFarmJobs_TheStandInAnswersAsTheGateDoes`

**After:**
- `16-farm-packages-move`
- `18-sshd-container`

**Intent:** Hold the module and its two layers apart by a test, and write the PATTERN entries the task declares.

`TestNetworkModule_ImportsKeepTheModuleAndItsLayersApart` joins `cmd/lym/networkmodule_test.go`, whose tests are tier0, with the `//lym:guard` marker.
It walks every Go file of `lymnet`, tests included, through `scankit`, and fails:

- on an import of `github.com/Knatte18/loomyard` or anything under it;
- on a production file of a network-layer package, or of one under `lymnet/internal/`, that imports a farm-layer package;
- on a package directory of the module that neither layer's list names, test support and `internal/` apart, so a new package is placed in a layer when it is made;
- on a listed directory that holds no Go file.

Each failure names its fix, as the test's neighbours do: hand the fact in or move the code; move the code to the farm layer;
add the package to `networkLayerPackages` or `farmLayerPackages`; drop the stale entry.

`networkLayerPackages` names `farmlisten`, `farmwire`, `lymrelease`, `netdirs`, `netlog`, `peerengine`, `spawn` and `sshdest`.
`farmLayerPackages` names `farmcaller`, `farmcore`, `farmjob`, `farmlang` and `farmserve`.
The layer rule reads production files, since a test of the link half connects a farm through the kit.
The judging function takes a file's path and imports, and the test gives it one break of each kind from literals ahead of the walk.
The walk shares `scankit`'s parses with the package's other guards, so a tier0 run grows by under 0.2 seconds.

`PATTERN.md` gains this line as the first of `## Code`'s entries after `PATTERN-file-length`:

```
- `PATTERN-network-module` — Writing network or farm code: in the `lymnet` module, importing no lym package, its network layer never its farm layer; lym reaches it through its API and its two interfaces; each owner a lym rule names has one module counterpart; tests use the module's test main. (test) — [background](pattern/PATTERN-network-module.md)
```

These two replace the lines of their entries:

```
- `PATTERN-test-stand-ins` — A stand-in: never for a repository module's state, records, config or output, save `lymnet`'s contract-tested stand-ins for lym; drive that module or move the test. Outside: below the one module reaching it, one per boundary, only recordings, held by a contract test. — [background](pattern/PATTERN-test-stand-ins.md)
- `PATTERN-test-isolation` — Testing package: hermetic git and `tmuxkit.Main`; shared support in one `internal/testkit/<kit>/`; a read-only or unreadable directory via `permkit.Chmod`; hub fixtures via `hubforge`; a farm server started only through `lymbin`; in `lymnet`, its counterparts. (test) — [background](pattern/PATTERN-test-isolation.md)
```

These eight replace the lines of their entries too, shortened so that the overview does not grow:

```
- `PATTERN-language-table` — Choosing behaviour by a hub's language: only `langtable`'s rows; code only behind a declared kind, in one registry per concern that covers every kind; no row's file-name literal or named glyph alphabet elsewhere. (test) — [background](pattern/PATTERN-language-table.md)
- `PATTERN-lym-files` — Placing a file, temp dir, lock or link: tracked under `_lym`; cache under `.lym`; machine-wide and session-unreachable state under the user state dir; names only in `lymdirs`; temp via `lymtemp`; locks via `lock`, links via `fslink`. (test) — [background](pattern/PATTERN-lym-files.md)
- `PATTERN-gate-farm` — Peer tier runs: only `farmlisten` to `farmserve` over `farmwire`, both machines approving the hub; only the run's inputs travel; RAM and loopback only, no `/run`, vsock or root; forced-command logins; home masked; own-user: subuids. (test) — [background](pattern/PATTERN-gate-farm.md)
- `PATTERN-fabric-boundary` — Running git on warp or weft: only `internal/fabricengine`, in-process; destroying only in `destroy.go`, gc and expiry only in `housekeeping.go`, the board branch's rewrite only in `boltsquash.go`; hub writes via a hub `os.Root`. (test) — [background](pattern/PATTERN-fabric-boundary.md)
- `PATTERN-run-records` — Writing a run's friction note, usage or project record: only its one writer; findings, ask answers, fixer records and reports, landing record and index row are tracked. (test) — [background](pattern/PATTERN-run-records.md)
- `PATTERN-github-auth` — Calling GitHub: auth and gh only via internal/githubclient; issues only via lym selfreport create; pull requests and `internal/pullrequest` only in PR-Review, Finalize, `lym beam pr`, `lym beam ready` and pair teardown; no beam verb merges. (test) — [background](pattern/PATTERN-github-auth.md)
- `PATTERN-config-layers` — Changing config: layers only via `configengine`; a hub base file holds only tuned units; a meaning change ships a reinterpretation, a key move a move table, run by `hubreconcile`; a per-task setting is read only via `dobbyengine`'s lookup. — [background](pattern/PATTERN-config-layers.md)
- `PATTERN-pair-remote` — Record pushes, pair teardown, tag deletion: hub-round background push per repo on milestone or max age, records then code, yielding only to Bolt holds; only locked `pairteardown` tears down; only housekeeping expires archive tags. (test) — [background](pattern/PATTERN-pair-remote.md)
```

Each background already holds the detail its shortened line drops, such as what of a caller travels to a farm, the `lym-host` stage directories and the leased deletes of origin's archive tags.
Those files so keep their text, their opening and `Rule:` lines included.

`pattern/PATTERN-network-module.md` states:

- the two layers with their packages, and that a link carries consumer channels by name, so a consumer adds a channel and frame types from 64 up and no listener code;
- the list of channels with the frame types each takes, which a new consumer reads before it picks its own and adds itself to;
- what crosses into the module: its API, the job interface `farmjob.Jobs`, and plain data handed in at start; the second interface, the hub facts reader, belongs to the peer service, its one caller;
- the table of owners and counterparts: `logger` and `netlog`, `lymdirs` and `netdirs`, `lock` and `internal/filelock`, `state` and `internal/records`, `lymtemp` and `internal/tempdir`,
  `fswatch` and `internal/watch`, `fslink` and `internal/links`, `proc` and `spawn`, `gitexec` and `internal/gitstore`, the slot pool and the farm server's scheduler and run slot,
  `tmuxkit.Main` and `testmain.Main`, `tiergate` and `tiercheck`, `lymbin` and `farmstart`;
- which test holds each clause, by name.

`PATTERN-test-stand-ins.md` gains the exception: the stand-ins of the module for lym, where each lives and which contract test of lym holds it.
They are `farmstart.Jobs` and the fact sets of `netkit`; the hub facts reader's comes with the peer service.
`PATTERN-test-isolation.md` says that in the module a farm server starts only through `farmstart`, and drops what it still says of kits that await the move.
`PATTERN-leaf-packages.md` gains `lymnet/farmjob` and `lymnet/farmlang` with their closed import sets.
`docs/overview.md`'s paragraph on the module's test support names `farmkit` and `farmstart`.

**ImpactSummary:** One guard test and documentation; the guard passes on the tree as the earlier cards leave it.
