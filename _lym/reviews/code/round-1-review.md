---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/fabriccli/clone.go:75
    summary: "A dev build that clones a new hub that is not its sandbox writes, commits and pushes that hub's first config and markers, which the answer key's first bullet forbids and no added decision admits."
    fix: "Leave the code in place and defer this finding to the run's parent, who rules between two choices. Choice A: accept the exception, that a dev build writes the first config of a hub whose board holds none, because a new hub has no settings to rewrite and the clone's own later steps load that config. Choice B: keep the entry's rule without exception, so the clone of a new hub outside the build's sandboxes is refused with RefuseDevBuild's message. The exception is stated only in internal/fabriccli/doc.go, the comment at clone.go:74 and the change description."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabriccli/clone.go#writeCloneHubConfig
    summary: "The new hub a dev build clones outside its sandboxes lacks every per-worktree repo default, such as beam.yaml, so strict config loads fail there while the clone reports success."
    fix: "In writeCloneHubConfig, seed the per-worktree repo defaults when the later walk will not: read hubreconcile.BoardHoldsConfig(res.BoardDir) before the markers are written, and pass configsync.HubWideOptions{Apply: true, SeedDefaults: true} when it was false and sandboxhub.RefuseDevBuild(res.HubPath) is not nil; keep SeedDefaults false in every other case, so the installed build clones as today. The results loop already records each applied file, and absentRepoDefaults runs after it, so no file is recorded twice. Then correct the sentence in internal/fabriccli/doc.go that says the dev build writes none of the repo defaults. If the parent rules on F1 that such a clone is refused, this fix falls away. Unverified: that a sparse seed from the prime's anchor at this point in the clone gives the same bytes as the walk's seed."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/heddlecli/verbs.go:626
    summary: "The rule against rendered pages is built only in the hub walk: in a hub that is not its sandbox, a dev build's lym heddle set or remove, and its records replay, still rewrite the tracked heddle pages with the dev build's own shipped entries and orch role."
    fix: "In heddleCLI.saveLocked, after applyChange succeeds, return nil before the BoltFiles loop when sandboxhub.DevBuildLeaves(filepath.Dir(c.boltDir)) is true, so the entry is saved and the pages stay. For the replay, internal/heddleengine cannot import internal/sandboxhub, which already depends on it: give heddleengine.Replayer a func field told whether the pages of a Bolt checkout stay as they stand, skip the BoltFiles loop in Apply when it says so, and set it where cmd/lym/main.go registers the replayer, from sandboxhub.DevBuildLeaves on the hub of the checkout. A nil field renders as today. Extend the saveLocked and Replayer doc comments with the case. Unverified: that ReplayRequest.Dir is the hub's own Bolt checkout and not a temporary worktree, so read action.Path at internal/fabricengine/replay.go:844 first and have the hub path told if it is not; and that the heddle commit tolerates pages that were not rewritten."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/configcli/preset.go#runPreset
    summary: "Two config verbs still write tracked config from the dev build's own shipped content without asking the one decision: lym config preset, into the hub's default layer, and lym config reconcile --apply with no --layer, into the worktree's tracked files."
    fix: "In runPreset, after resolveReal succeeds, return output.Err(out, refusal.Error()) when sandboxhub.RefuseDevBuild(l.HubPath) returns a refusal. In runReconcile (internal/configcli/reconcile.go), do the same before configsync.ReconcileAll when apply is true and the board dir exists, so a dry run and a repository outside a hub go on as today. Add both as rows with the dev channel to the refusals table of TestConfigOverRealHub: that loop prefixes every row with reconcile, so the preset row needs the verb in the row or a call of its own beside the loop. Change the help sentence in configcli.go to say a dev build applies a reconcile only in a hub that is its sandbox, and say the same of the preset in its help, within the 2000-byte help cap."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: tools/deploy/main.go:49
    summary: "The Checkout stamp does not survive every checkout path: a checkout reached through a link outside its hub is stamped with the link's path, so its hub is read wrongly and every sandbox refused, and a path with an apostrophe breaks the quoted linker flag."
    fix: "In run, when dev is true, resolve root with filepath.EvalSymlinks before forming the flag and return its error. Quote the -X value with double quotes when the resolved path holds a single quote, and return an error naming the path when it holds both kinds. Keep the literal text the stamp test in tools/deploy/main_test.go searches for in main.go, or change that test's expected text in the same edit."
  - id: F6
    severity: LOW
    class: scope
    origin: handler
    location: internal/stencilcli/cli_integration_test.go#TestStencilCLI_Scenario
    summary: "The refusal of lym stencil sync has no test, though a dev build overwriting another hub's stencils is the failure this change fixes and sync is the verb that force-refreshes them."
    fix: "In TestStencilCLI_Scenario, add one step that sets buildinfo.Channel to buildinfo.ChannelDev and restores it, runs sync through runCLI, and asserts exit code 1, an error holding the text run the installed lym, and an unchanged board HEAD and status. Put it before the first sync step, so the board copies differ from what a refresh would write. Unverified: whether the test runs in parallel; if it does, drop t.Parallel with a comment naming the process's build channel."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelconfig/template.yaml:3
    summary: "The template's comment on sandbox_hubs lists what the key grants but not the new grant to dev builds, though the refusal sends the operator to that key."
    fix: "Extend the comment above sandbox_hubs in internal/creelconfig/template.yaml with: a dev build made in this hub may bring them up and write their hub-wide files."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/beamcli/doc.go:73
    summary: "The package docs of beamcli, adoptcli and configcli describe the changed verbs and their refusals without the dev build refusal, which the entry asks the doc.go files to stay true on."
    fix: "Add one sentence to each: in internal/beamcli/doc.go under start-goal and under start, that a dev build refuses in a hub that is not its sandbox; in internal/adoptcli/doc.go under The verb, that a dev build refuses there every form but --archives, the hidden check included; in internal/configcli/doc.go under Reconcile, that a dev build applies --layer default only in a hub that is its sandbox, widened to what F4 changes."
---

The change does what the entry asks on its main paths.
One decision in `internal/sandboxhub` is asked by the reconcile walk, the seeding and the four start verbs, and each start verb refuses before it writes or starts anything.
No finding is BLOCKING.
The MEDIUM findings are one exception the parent has to rule on, one incomplete state that exception leaves, and two sets of writers the rule does not reach.

I ran no test: the review read the code, and checked with `go list` how Go names a checkout reached through a link.

### [MEDIUM] A dev build still writes the first config of a new hub that is not its sandbox

**Location:** `internal/fabriccli/clone.go:75`

**Issue:** The entry says a dev build "writes no tracked hub-wide file of a hub that is not its sandbox: no config reconcile, no marker".
`leaveConfig` is true only when the board already holds config, so for a new hub `writeCloneHubConfig` writes the markers and the hub-wide config, and the clone commits and pushes them.
The record's one added decision admits harden sandboxes alone and says "No other unlisted hub does."
The reason in the code comment is sound as far as it goes, since `CloneAndWire` itself loads the config to wire the prime, but the exception is the parent's to accept.

### [MEDIUM] The new hub such a clone leaves cannot load its per-worktree config

**Location:** `internal/fabriccli/clone.go#writeCloneHubConfig`

**Issue:** `ReconcileHubWideAt` runs without `SeedDefaults`, and `ReconcileAll` leaves an absent worktree file absent in a hub.
The walk that used to seed the repo defaults now returns at `internal/hubreconcile/walk.go:59`.
`dobbyengine.LoadConfig` loads strictly (`internal/dobbyengine/config.go:260`), so an absent `beam.yaml` ends in `missingBaseError`.
Later dev builds never repair the hub, since their walk is skipped too; a walk of the installed lym does.
The same clone also warns that the hub's config stays as it stands, right after writing it.

### [MEDIUM] Heddle's tracked pages are still rendered by a dev build outside its sandboxes

**Location:** `internal/heddlecli/verbs.go:626`

**Issue:** The entry's list ends with "no rendered page".
The walk's render is gated, but `saveLocked` renders every `BoltFiles()` page after `lym heddle set` and `lym heddle remove`, and `Replayer.Apply` does so on a records replay (`internal/heddleengine/replayer.go:113`).
Those pages show the binary's shipped entries and its embedded orch role (`internal/heddleengine/orchprompt.go`), so the dev build's own text is committed to the hub.

### [MEDIUM] Two config verbs write the dev build's own content without asking

**Location:** `internal/configcli/preset.go#runPreset`

**Issue:** `lym config preset` writes the values of the binary's shipped language table into the hub's default layer and commits them.
The operator names only the language, so this is not a write whose values the operator gave.
`lym config reconcile --apply` with no `--layer` prunes and moves keys of the worktree's tracked files by the dev build's templates (`internal/configcli/reconcile.go:60`), the same write the clone and the walk now leave out.
Both miss the rule this diff adds to `pattern/PATTERN-config-layers.md`.
I kept this at MEDIUM: a preset is a table row rather than a template, the worktree files are not hub-wide, and both run only on an explicit command.

### [LOW] The checkout stamp fails for a linked path and for an apostrophe

**Location:** `tools/deploy/main.go:49`

**Issue:** `devBuildMayWrite` takes the hub from the parent directory of the stamped path.
Go reports a package directory by the link's path when the shell stands in a linked checkout, which I confirmed with `go list`, and `devbin.RepoRoot` derives the root from such a path.
The parent is then the link's directory, no sandbox list is found there, and every sandbox is refused with no cause named.
The refusal is on the safe side.
An apostrophe in the path ends the single-quoted value early, and I did not run that build.

### [LOW] No test reaches the refusal of `lym stencil sync`

**Location:** `internal/stencilcli/cli_integration_test.go#TestStencilCLI_Scenario`

**Issue:** The change description says this refusal has no test of its own.
Every other gate the diff adds outside `internal/hubgeom` is reached by a test, and `sync` overwrites and commits every stencil and spec, which is the damage the entry reports.

### [LOW] The creel template does not say what the list grants a dev build

**Location:** `internal/creelconfig/template.yaml:3`

**Issue:** The package doc and the field comment in `internal/creelconfig` name the new grant.
The template comment, which the operator reads where the key is set, still lists only what run sessions and the orch may do.

### [LOW] Three package docs leave out the dev build refusal

**Location:** `internal/beamcli/doc.go:73`

**Issue:** `internal/beamcli/doc.go` lists what `start-goal` refuses without it, `internal/adoptcli/doc.go` describes the adopt and its check without it, and `internal/configcli/doc.go` says an applied `--layer default` passes the write guard and commits.
`internal/machinecli/doc.go` did get its line.

## Rejected

- `lym stencil sync` and `lym config reconcile --layer default --apply` refuse where the entry says every other verb goes on (lens code-scope): the write is all these calls do, so there is nothing to go on with, and an error says that nothing was written more clearly than an ok envelope with a warning.
- `lym adopt check` refuses though the entry names `lym adopt` alone: it is a subverb that reconciles the hub and brings beams up, so the entry's reason covers it.
- `lym adopt --archives` runs ahead of the check: it only reads owners and tags.
- The statements removed from the `lym machine start` and `lym adopt` help are still true, but the help cap of 2000 bytes in `cmd/lym/clitree_test.go` forces cuts, and the package docs still hold them.
- The line removed from `pattern/PATTERN-config-layers.md` is still true, but the size cap on background files forces a cut, and `internal/hubreconcile/doc.go` states it.
- `ensure` returns before the warning when the build stamp is current: that stamp names this very build, so nothing was left out.
- `lym fabric reconcile` reports the skip under `hub_config_detail` beside the seed pass's warning: the field says why this verb's own heal did not run.
- `ReconcileCellNames` returns an error for a dev build: it did so before when a reconcile was skipped, and the write it guards would not count.
- `orchcli.BeamUp` is reachable from a loom row and the prime's dobby watch without the check: the entry names four verbs, and the rest go on.
- `TestBeamHubFlow` and `TestCLI_EachVerbReachesItsOwnRefusal` lost `t.Parallel`: they now stamp the process's build channel, and a comment in each says so.
