---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/fabriccli/clone.go:73
    summary: The first-write check never fires on a real `lym fabric clone`, the case the Goal reports, because CloneAndWire writes and commits every hub-wide module's base file on the board before hubreconcile.Ensure walks it, so holdsNoModuleConfig returns false and loom.code.auto_accept and orch.remote_control are still flagged and mailed.
    fix: "Settle the first write where the hub is known to be new, before anything is written to the board: add to internal/hubreconcile an exported function, for example MarkReinterpretationsOnFirstWrite(boardDir string) (written []string, err error), that returns nothing when holdsNoModuleConfig(boardDir) is false and otherwise writes every registered reinterpretation's marker (configengine.ReinterpretedMarker over reinterpretationModules()) and returns their board-relative paths. Call it in CloneAndWire at internal/fabriccli/clone.go before the configsync.ReconcileHubWideAt call at line 73, appending one fabriclayout.KindFileWritten per marker to rec and returning through fabricengine.AbandonSeededClone on error, so the markers join the `fabric clone: record repo-wide config` commit at line 86 and the walk at line 155 finds every marker present and judges nothing. A join of an existing hub already holds module files on its board, so it writes nothing. Keep the walk's own firstWrite check, or reuse the new function from it, so a board with no config reaching the walk by another path behaves the same. Update the `Config reinterpretation` rule in pattern/PATTERN-config-layers.md, which says only hubreconcile's walk applies a reinterpretation, to name the clone's marking step, since the diff already edits that paragraph."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: docs/research/typescript-hub-trial.md:7
    summary: The change acts on the study's `fresh-hub-reconcile-notice` gap, but the study's yaml preamble and its index entry still read `open; nothing has yet acted on the study.`, which PATTERN-research-preamble forbids.
    fix: "In docs/research/typescript-hub-trial.md, rewrite the preamble's `outcome` to name the `fresh-hub-reconcile-notice` gap as acted on, by what change, and the other gaps as still open; keep `status: open` while gaps remain. Rewrite the matching `Outcome:` line of the typescript-hub-trial entry in docs/research/README.md (line 278) to the same text, in the same commit as the code change."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hubreconcile/ensure_integration_test.go#TestEnsure_FirstConfigWriteMarksEveryReinterpretationAndMailsNothing
    summary: The test builds its new hub by removing the board's whole config directory, a state the clone never hands the walk, since the clone has already committed header-only hub-wide files; the test passes while the reported clone path still warns.
    fix: "Replace the fixture's state with the one the clone produces: drive the clone itself, through fabriccli.CloneAndWireFromLocalBares from an integration test in internal/fabriccli, with a recording notifier installed through hubreconcile.InstallNotifier (process-global, so that test does not run in parallel and says why), and assert that the notifier receives no line and that the board tracks every registered reinterpretation's marker after the clone. Drop or keep the hubreconcile test only if it covers a board state that some production path produces. Unverified: that the clone-driven test fails on the code before F1's fix; run it once without the fix to see it fail."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubreconcile/doc.go:82
    summary: The package doc says a board holding no module config file is a new hub's, and the walk.go:240 comment and pattern/PATTERN-config-layers.md say the same case is the hub's first config write, but a new clone's board holds every hub-wide base file before the walk runs.
    fix: "Once F1's fix lands, rewrite doc.go:82-83, the reconcileHubWide comment at walk.go:240-241 and the added lines of pattern/PATTERN-config-layers.md so they state where the first write is settled: the clone marks every reinterpretation on a board that holds no module config file, and the walk does the same for such a board. Drop the claim that a new hub's board reaches the walk with no config file."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: "The change description claims the change removes the reported clone warnings and that removing the board's config directory leaves the state a new clone's board is in; per F1 a new clone's board holds the hub-wide files clone.go:73 wrote, so neither claim holds."
    fix: "After F1 and F3 are fixed, rewrite the Change and Tests sections of _lym/landing/summary.md to describe the clone-side marking and the clone-driven test, and remove the sentence that the removed config directory is the state a new clone's board is in."
---

### [BLOCKING] The first-write check does not reach the reported clone path

**Location:** `internal/fabriccli/clone.go:73`, with the check at `internal/hubreconcile/walk.go:287`

**Issue:** `CloneAndWire` runs `configsync.ReconcileHubWideAt(res.BoardDir, res.WeftBase, configsync.HubWideOptions{Apply: true})` and commits the board at line 86, then calls `hubreconcile.Ensure` at line 155.
In `decideHubBaseFile` (`internal/configsync/hubbase.go`) an absent hub-wide file sets `changed := !in.present` and is written as `configengine.SparseBaseHeader`, or as the template for the seed-only module; `ReconcileHubWideAt` writes it under `Apply` (`internal/configsync/configsync.go:530-538`).
So when the walk reaches `holdsNoModuleConfig` the board already holds the agent, fabric, gate and run-profile files, `firstWrite` is false, and the walk seeds `loom.yaml` and `orch.yaml` under `SeedDefaults` and runs `FlagCodeAutoAccept` and `FlagRemoteControlDefault` on them.
Both flag a file that sets no value (`internal/loomengine/reinterpret.go:31-46`, `internal/orchengine/reinterpret.go:30-37`), and `mailOrch` logs the missing notifier: the two warnings the Goal reports.
The commit's `Root-Cause:` line names the right defect, Rewrite running on files the walk just seeded, but the diff does not remove it on the path where it showed.

### [BLOCKING] The study the change acts on still says nothing acted on it

**Location:** `docs/research/typescript-hub-trial.md:7`, with its index entry at `docs/research/README.md:278`

**Issue:** The study lists the gap `fresh-hub-reconcile-notice` (line 83), which this change addresses.
`pattern/PATTERN-research-preamble.md` says a change that acts on a study updates the report's preamble and its index entry in the same change; the range's one commit touches neither file.

### [MEDIUM] The new test's fixture is not the state the clone produces

**Location:** `internal/hubreconcile/ensure_integration_test.go#TestEnsure_FirstConfigWriteMarksEveryReinterpretationAndMailsNothing`

**Issue:** The fixture runs `git rm -r` on the board's config directory, which leaves no module file.
A clone's walk starts from a board with committed header-only hub-wide files, so the test passes while the reported warnings still come back through `lym fabric clone`.
On the code before the change the test does fail, since the walk then flags the seeded loom and orch files; it pins a board state no production path hands the walk.

### [MEDIUM] Docs state a first-write case the clone never produces

**Location:** `internal/hubreconcile/doc.go:82`

**Issue:** The package doc's "A board that holds no module's config file, as a new hub's", the matching `reconcileHubWide` comment at `walk.go:240-241` and the added lines of `pattern/PATTERN-config-layers.md` describe a new hub as reaching the walk with no module config file.
`clone.go:73-86` writes and commits every hub-wide base file before the walk runs, so the docs disagree with the code they describe.

### [MEDIUM] The change description claims a fix the diff does not make

**Location:** `_lym/landing/summary.md`

**Issue:** Its Tests section says removing the board's config directory leaves the state a new clone's board is in, and its opening frames the change as removing the clone's warnings.
Per the first finding, neither holds on the clone path.
The Merge danger call, `one-way` with blast radius `hubreconcile`, matches what the diff touches: marker files on the board, which later walks read.

## Rejected

- Retired module edge (code-correctness, LOW): `holdsNoModuleConfig` ignores a retired module's file. A board holding only a retired module's file and no registered one comes from no reconciled hub, since every reconcile writes the hub-wide base files, so no production path reaches it.
- Pair worktrees edge (code-correctness, LOW): a board with no module file but with pairs whose `beam.yaml` the beam changes read. The fork itself found no production path that makes it: pairs are made only on a hub whose clone already wrote the board's hub-wide files.
