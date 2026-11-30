# Card 7 — llmrec-recording-format

**Create:**
- `internal/testkit/llmrec/doc.go`
- `internal/testkit/llmrec/testmain_test.go`
- `internal/testkit/llmrec/testdata/README.md`
- `plan:internal/testkit/llmrec#Recording` -> `type Recording struct`
- `plan:internal/testkit/llmrec#Source` -> `type Source struct`
- `plan:internal/testkit/llmrec#Effect` -> `type Effect struct`
- `plan:internal/testkit/llmrec#EffectKind` -> `type EffectKind string`
- `plan:internal/testkit/llmrec#ProcessRead` -> `type ProcessRead struct`
- `plan:internal/testkit/llmrec#Readings` -> `type Readings struct`
- `plan:internal/testkit/llmrec#Bindings` -> `type Bindings = tmuxrec.Bindings`
- `plan:internal/testkit/llmrec#DeriveBindings` -> `func DeriveBindings(base Bindings) Bindings`
- `plan:internal/testkit/llmrec#Load` -> `func Load(path string) (Recording, error)`
- `plan:internal/testkit/llmrec#Save` -> `func Save(path string, rec Recording) error`
- `plan:internal/testkit/llmrec#Embedded` -> `func Embedded(name string) (Recording, error)`
- `plan:internal/testkit/llmrec#Names` -> `func Names() []string`
- `plan:internal/testkit/llmrec#Scenario` -> `type Scenario struct`
- `plan:internal/testkit/llmrec#ConfigSet` -> `type ConfigSet struct`
- `plan:internal/testkit/llmrec#ApplyConfig` -> `func ApplyConfig(dirs configengine.Dirs, layer configengine.Layer, sets []ConfigSet) error`
- `plan:internal/testkit/llmrec#TestApplyConfig_SetsEachKeyThroughTheModulesSpec` -> `func TestApplyConfig_SetsEachKeyThroughTheModulesSpec(t *testing.T)`

**Uses:**
- `internal/testkit/tmuxrec#Recording`
- `internal/testkit/tmuxrec#Bindings`
- `internal/testkit/tmuxrec#Call`
- `internal/configengine#Set`
- `internal/shuttleengines#ProjectDir`
- `internal/testkit/ghrec/testdata/README.md`

**Intent:** Create `internal/testkit/llmrec`, the one stand-in for an LLM provider session below the engine and reed (D1), with its recording format and scenario definitions.

`doc.go` is the package doc: what a recording holds, that every value lym chose is a placeholder bound to the replaying test's own value (D4), that replay answers only what was recorded, that recordings live in `testdata` with their source and are never written by hand, that the kit never imports a concrete engine and reaches the Claude engine through `internal/shuttleengines`, and the bounds D2 to D5 name.
It states the kit's `os/exec` exemption and its bound, which card 9 brings in with the spawn.

The format, one JSON file per scenario:
- `Recording` holds `Source`, `Tmux tmuxrec.Recording` (the tmux calls in `tmuxrec`'s call format, placeholders included), `Offsets []int64` (each tmux call's offset from the run's start in milliseconds, index for index beside `Tmux.Calls`), `Effects []Effect`, `Process []ProcessRead`, `Readings`, and `Cwd` and `ProjectDir`, the session's recorded working directory and project directory, both as placeholders.
- `Source` names the command, date, Claude version, tmux version, OS, engine and model choice (D4, D6); the recording `tier3` test fills the Claude version from the `claude` binary's `--version` line (card 11).
- `EffectKind` is one of four constants, `hook`, `provider-file`, `worktree-write` and `commit` (D2).
  `Effect` holds its kind, `OffsetMS`, `Call` (the index of the tmux call that follows its snapshot) and `Hook` (the capture sequence number of the captured hook that follows it, zero for none), and per kind: `Event`, `Payload` and `Recorded` for a hook, `Recorded` saying whether the run's settings record that hook's event in the events file (card 8); `Path` and `Content` for a provider file or a worktree write; `Message` and `Paths` for a commit.
- `ProcessRead` is one answer the process seam gave: `OffsetMS`, `PID` as a placeholder, `Alive` and `Start`.
- `Readings` are what lym read from the session, compared and never free text (D6): `Outcome`, `TurnEnds` (the turn-end readings), `Startup` (the startup classification of each captured screen, in call order), `Signals` (the signal kinds the engine's `ParseSessionSignals` reads), and `Transcript` (the located session count and the entry kinds the transcript reading returns).
- The placeholder names are exported constants, one per value D4 lists: the bound directories (`{worktree}`, `{scratch}`, `{hub}`, `{runs}`), reed's session name, the hub shortname, the slug, strand names and guids, the provider session id, the run id, the config directory, the provider home and the `lym` path, and `{provider-pid}`.
  Two more name the forms D4 derives: `{project-dir}`, the encoded project directory, and the transcript path in hook payloads, which is `{project-dir}` joined with the session id and placeholds through those two.
  `DeriveBindings` fills the derived ones from the base bindings: `{project-dir}` through `shuttleengines.ProjectDir` over the bound config directory and cwd, and the registry file name from the bound pid, so a recorder and a replay derive them by the engine's rule alike.
  `Bindings` is `tmuxrec.Bindings`, so binding and placeholdering are tmuxrec's `Bind` and `Placehold`.
- `Load` and `Save` read and write one file, as `tmuxrec.Load` and `tmuxrec.Save` do; `Embedded` and `Names` read the recordings embedded from `testdata` with `//go:embed testdata`.
  `testdata/README.md`, modelled on ghrec's, says each file is one scenario's recording written by its `tier3` test with `-llmrec.write`, names its source, and is never written or edited by hand; it also keeps the embed pattern non-empty before the first recording lands.

The scenario definitions (D6's one-fixture rule):
- `Scenario` holds the scenario's name, its model-spec, its turn limit, its `[]ConfigSet`, and its fixture fields; card 11 adds the first scenario value.
- `ConfigSet` names a module, the module's own spec function and the key-value pairs set in it; `ApplyConfig` sets each through `configengine.Set` over that spec, in order, so the recorder and every replaying test set the launch-shaping config alike (D4) and no config file is written by hand.

`TestApplyConfig_SetsEachKeyThroughTheModulesSpec` is `tier0` in the kit's internal tests: two sets over the shuttle module's spec under a `t.TempDir()` anchor, after which the module's loader reads both values, and an unknown key returns `configengine.Set`'s error.
A second row pins `DeriveBindings`: base bindings of config directory `/c`, cwd `/w/a.b` and pid `4242` derive `{project-dir}` as `/c/projects/-w-a-b`, written from the rule's own encoding, and the registry file name `4242.json`.
It adds about 0.1 seconds to one `tier0` run.

`testmain_test.go` is a support file, `untagged`, whose `TestMain` runs the package tests through `tmuxkit.Main`.
