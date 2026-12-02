```yaml
lens: interactions
outcome: reported
```

Interactions lens: checking pairs of decisions in the record that act on the same state, then checking each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D2 pass × D3 hub `tapestry.yaml` stub (stub written only after the values reach the hub `jacquard.yaml`): held.
- D2 pass × Constraints seed bullet: held. Each module's turn reads its file at the start of the turn (`configsync.go:507-515`), so a file the pass created is already present.
- D2 pass × D3 emptied hub `loom.yaml` becoming the header-only base: held. Hub write path at `configsync.go:657-660`.
- D2 pass × D3 removal of worktree `tapestry.yaml` × walk commit list: held, as long as the pass reports an applied worktree-layer Result. Deletions are staged (`bolt.go:49`), and an existing prune already deletes files the walk then commits.
- D2 pass at the head of `ReconcileAll` × `loom`'s prune once its table drops the flat names (D1): held, because the pass runs first.
- D2 flat names × motif's own move table nesting them (scalar plus flat case in AC1): held. The scalar becomes `motif.discussion.model`, so `motif.discussion` is a mapping before the flat key nests under it.
- D3 snapshot/restore × D2 pass, hub layer: held. `snapshotConfig` reads the whole config dir and records the registered `jacquard` and `motif` files as absent (`walk.go:583-608`).
- D3 snapshot/restore × D2 pass, worktree local layer: held. D3 adds `tapestry.local.yaml`, which `LocalFile` puts under `.lym`, not the config dir.
- D3 operator stub removal × the dry run plus apply that `reconcileDefaultLayer` runs (`hubwide.go:201-235`): held. `snapshotBoardConfig` covers the config dir.
- D3 stub × D5 load warning: held. `tapestry` is unregistered, so nothing loads the stub.
- D4 in-memory move in `checkProfiles` × D5 refusal of a `lym config profiles` set: **broken**, see F1.
- D4 in-memory move on the seed (`battencli`) × `PrepareRunSettings` refusing (D4/D5) inside `LayerRunSettings`: held, as long as battencli moves both the profile and the task settings before it calls.
- D4 block move in the walk × `ReinterpretJacquardBlocks`: held in either order. In the walk the hub-wide reconcile runs before `applyReinterpretations` (`walk.go:261`, `278`).
- D4 `carryMovedRunSettings` × D5 write refusal: held. The carry rewrites through `boardengine` and does not pass through `validateRunSettings`.
- D2/D5 single-pair reconcile × D3 hub stub: held. `reconcilePair` never touches hub files.
- "Added after Discussion: Land config-version-skew first" × Open risks bullet and question ledger Q6: **broken**, see F2.
- AC1, AC3 (`ReconcileHubWideAt` with `SeedDefaults` off) and AC4 (`configreg`) × D2/D3/D4: held. AC4's `lym config profiles` refusal is affected by F1.
- D7 × D2/D3: held.

**Findings**

**F1 — MEDIUM, design, `_lym/discussion/decision-record.md#D4`**
- Summary: D4 puts the profiles-set refusal ahead of `CheckLoad` in `setChecked`, but a `lym config profiles` set of the hub `profiles.yaml` never reaches `setChecked`. It is checked through `checkHubModule`, which runs `CheckLoad` (`checkProfiles`). Because `checkProfiles` now moves old names in memory, that hub-file set would accept `tapestry.<key>` and `loom.discussion.<key>`, contrary to D5.
- Evidence:
  - `internal/configcli/configcli.go:258,322,341`: `setChecked` serves only the worktree, local and machine layers.
  - `internal/configcli/hubwide.go:386-392,426-434,521-528`: the hub-file write checks with `checkHubModule` → `module.CheckLoad`.
- Fix: in D4 and D5, place the old-name refusal for a profiles write on every profiles write path, hub (`checkHubModule` / the hub write in `hubwide.go`) and local, or in one helper both call before `CheckLoad`. Make AC4's profiles set drive the hub-file write.

**F2 — LOW, consistency, `_lym/discussion/decision-record.md#Open risks`**
- Summary: the Open risks bullet still says whether this build waits for `config-version-skew` "is the parent's ordering call when the Sketch is split". Question ledger Q6 in `support-log.md` still reads "open". The added entry "Land config-version-skew first" settles both.
- Evidence: `decision-record.md:187-191` against `decision-record.md:222-223`; `support-log.md:334`.
- Fix: drop the ordering sentence from Open risks, keeping the ownership of the skew if it is still wanted, and mark Q6 settled by the added entry.

Tool calls (no throwaway repository was created):
1. Grepped for `setChecked` and `CheckLoad` callers in configcli, and for validation in `RewriteRunSettings`. My context did not show which write path a profiles set takes.
2. Read `configcli.go:350-378` and `hubwide.go:370-395` to see how hub-wide writes are checked, which the manifest lacked.
3. Grepped for `checkHubModule` and `validateHubFile` callers to confirm the hub-file write path for `profiles`.
