# Card 8 — squash-switch-wiring

**Create:**
- `plan:internal/beamcli#hubBoltSquash` -> `func hubBoltSquash(prime *lymcwd.Location, geom dobbyengine.Geometry) dobbyengine.BoltSquashDeps`
- `plan:internal/fabricengine_test#TestLoadConfig_ReadsTheBoltSquashSwitch` -> `func TestLoadConfig_ReadsTheBoltSquashSwitch(t *testing.T)`

**Edit:**
- `internal/fabricengine#Config`
- `internal/fabricengine#ConfigSpec`
- `internal/fabricengine/template.yaml`
- `internal/beamcli#hubDobbyDepsStarting`

**Uses:**
- `plan:internal/fabricengine#Bolt.Squash`
- `plan:internal/fabricengine#BoltSquashKey`
- `internal/fabricengine#EnvSyncOptions`
- `internal/fabricengine_test#newBroadHub`
- `internal/configengine#ConfigFile`
- `internal/fabriclayout#BoltDir`
- `plan:internal/dobbyengine#BoltSquashDeps`
- `internal/beamcli#hubCacheTrim`
- `internal/beamcli#dobbyActor`
- `internal/fabricengine/doc.go`
- `internal/beamcli/doc.go`

**After:**
- `5-bolt-squash-verb`
- `7-dobby-daily-squash`

**Intent:** Add D4's switch and wire the prime dobby's squash seam to the fabric verb.

The switch. `fabricengine.Config` gains `BoltSquash bool` under `yaml:"bolt_squash"`, named by `BoltSquashKey`, which card 5 created.
`ConfigSpec` gives it `configengine.CategoryCrossPair`, as for the pathspec: it reaches every worktree and every machine of the hub, so no machine override sets it; the spec's doc comment names it.
`template.yaml` ships `bolt_squash: false`, with a comment saying that it rewrites the board branch's history, folding its commits older than seven days into one baseline and then one commit per day, at the prime dobby's first tick of each UTC day;
that the operator turns it on, from the prime worktree, once every machine of the hub runs a lym that realigns onto a squashed board branch; and that it is hub-wide.
No card writes a hub's config: the default is off, and only the operator or the hub orch turns it on (D4's bound).

The seam. `hubBoltSquash` in `internal/beamcli/dobbyprime.go`, beside `hubCacheTrim`, returns the `dobbyengine.BoltSquashDeps`:
- `Enabled` loads `fabricengine.LoadConfig(fabricengine.ConfigDirs(prime))` at each call and answers its `BoltSquash`.
- `Squash` runs `fabricengine.NewBolt(geom.BoardDir).Squash(now, fabricengine.EnvSyncOptions())`, as `pullBolt` passes its pull, and maps the result's outcome, folds and tips onto the report field for field.
  It appends the result's replay losses to the board through `boardengine.AppendReplayLosses` under `dobbyActor(geom.HubRoot, geom.Slug)`, as `pullBolt` does.
`dobbyprime.go`'s header comment names the board squash among the prime-only seams.

`hubDobbyDepsStarting` sets `deps.BoltSquash = hubBoltSquash(prime, geom)` in its prime-only block, on the line that already assigns `deps.TrimBuildCache`, `deps.TenterPolicy`, `deps.TenterBudget` and `deps.Logins`.
`internal/beamcli/dobbydeps.go` stands on the file-length ratchet at its line count and may only shrink (PATTERN-file-length), so the assignment joins that line and adds none.

The dobby's tier0 test pins the job's behaviour through the seam, and the fabric verb has its own flow test.
The switch read is the one guard on the force-push, so `TestLoadConfig_ReadsTheBoltSquashSwitch` (tier1, package `fabricengine_test`, in `internal/fabricengine/broadsquash_test.go`, card 5's tier1 file, which card 8 runs after) pins it over a hub from the package's own `newBroadHub`:
`fabricengine.LoadConfig(fabricengine.ConfigDirs(h.Location))` answers `BoltSquash` false from the shipped template, and true once the test writes `bolt_squash: true` with `os.WriteFile` to `configengine.ConfigFile(fabriclayout.BoltDir(h.Path), "fabric")`, the path `hubforge.SeedFabricConfig` writes.
The write is left uncommitted, since `LoadConfig` reads the file from disk through `configengine.Load`, and the helper's commit is its only other effect.
Card 8 adds no builder call to the package, so the builder cap card 5 raises stands.
A wrong yaml tag or a template default of true fails it.

**ImpactSummary:** One new hub-wide key defaulting off, one prime-only seam wired on an existing line and one config test; no other dobby's deps and no existing key change.

**Commit:** 8: Wire the board squash behind the default-off fabric.bolt_squash switch
