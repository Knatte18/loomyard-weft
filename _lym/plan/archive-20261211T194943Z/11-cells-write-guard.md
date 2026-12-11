# Card 11 — cells-write-guard

**Create:**
- `plan:internal/configcli#refuseTaskStrandCellWrite` -> `func refuseTaskStrandCellWrite(dirs configDirs, module string, keys []string) error`

**Edit:**
- `internal/configcli#dispatch`
- `internal/configcli/doc.go`
- `internal/configcli#TestConfigOverRealHub`

**Uses:**
- `plan:internal/beamsetting#AutonomyCellsKey`

**After:**
- `5-autonomy-cells-config`

**Intent:**
A run's agents cannot widen their own calls through a beam's tracked beam.yaml (D8).
`refuseTaskStrandCellWrite` refuses a write when all of these hold:
the module is beam;
a key, as `writtenKeys` gives them for a `--set` or an `--unset`, equals `beamsetting.AutonomyCellsKey` or opens with it and a dot;
the write's layer, as `dirs.layerFile` resolves it, is the worktree layer;
and the strand name in `agentname.StrandNameEnv` carries a slug (`agentname.TaskSlug`) and is no orch strand (`creelengine.IsOrchStrand`).
Its message names the key and "way forward: the operator or the beam's orch runs the write in the beam's worktree".
`dispatch` calls it before `setModule` on both the `--set` and the `--unset` path.

What it lets through, and its bound: a beam's orch passes, though its name carries the beam's slug; a session with no strand name or a slug-free one passes; any other `lym config beam` write is taken as today.
A bare `lym config beam` at the worktree layer opens the file in the editor and writes it whole with no guard; that path needs a terminal, which a run's agents do not hold, so it stays a bound like a hand edit.
The default layer, the prime's Bolt file, keeps `refuseHubWrite`'s guard, and the local and machine layers refuse the key by its Guard category (card 5).
Like the hub-wide guard it reads the strand name the caller's environment holds and guards a mistaken write, not a determined agent: a hand edit of the file is not refused.
`configcli/doc.go` lists the refusal beside the hub-wide one.

Test (D8 acceptance).
`TestConfigOverRealHub`'s `guardRows` (tier1) gain two rows run in the task pair with `--layer worktree`, the checked file the pair's own beam.yaml:
`--set autonomy_cells.queue-move@halts=operator` under the strand `ly:<slug>:webster` is refused naming the operator or the beam's orch, the file unchanged;
the same set under `ly:<slug>:orch` is taken, the file holding the entry.
The test's loop gains a branch beside its machine-layer one: a row with `layer: "worktree"` checks `configengine.ConfigFile(<the row's cwd's anchor>, row.module)`, the task pair's own beam.yaml, in place of the Bolt file.

**ImpactSummary:** one new guard on configcli's set and unset paths, refusing one key at one layer for task strands; every other config write is untouched.
