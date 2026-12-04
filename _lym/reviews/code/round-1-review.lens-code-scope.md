```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the board entry's goal points.

**Decisions.** The record has no `Added after Discussion` entries, so the decisions are the three Idea bullets under `## Goal`:
- **G1.** A waiting run merges the parent's head, runs the finalize gate's tiers before the lock (on the farm when it has room), and starts its fixer on a failure.
- **G2.** Under the lock, a run whose pre-verified head still matches the parent's head lands on that result; otherwise the batch gate runs as now.
- **G3.** The farm's slot count, now `farmserve.DefaultSlots`, becomes a setting.

**Changes → decision**
- **C1, pre-verify before the lock wait → G1.**
  - `finalize_preverify.go`: `preVerify`, `otherLockHolder`, `preVerifyTip`.
  - The `Call` loop hook at `finalize.go:379-385` and the `Finalize.preVerified` field.
  - The `Call` doc lines, `internal/landingshed/doc.go:74-85` and `pattern/PATTERN-landing.md:17-21` (the pattern edit is forced: it describes the new behavior).
  - `finalize_preverify_test.go`, rows 1 and 3.
- **C2, landing on the pre-verified pass → G2.**
  - `preVerifiedStands`, the `leads` exclusion at `finalize.go:645` and `checkGate`'s up-to-date shortcut (`finalize_preverify.go:845-853`).
  - The `gateAndFix` doc line at `finalize.go:1252`.
  - Test rows 1 and 2.
- **C3, slot count setting → G3.**
  - Config: `FarmSlotsKey`, `FarmConfig.Slots`, the decode and the negative-count refusal, the `ConfigSpec` machine category, `template.yaml` and the `gateslot/doc.go` lines.
  - Start script: the new `slots` parameter of `renderFarmStartProgram`, `renderInstallProgram` and `renderStartScript`, the `serve_flags` array and `startFarmOverSSH`.
  - Farm server: `farmwire.SlotsFlag`, the `-slots` flag in `serveOptions`, the `lymfarm` package doc and the `DefaultSlots` doc tweak.
  - `docs/gate-farm.md`, `docs/overview.md:1064`, `gatecli/doc.go:433`, and the `TestLoadConfig` rows in `config_test.go`.
- **C4, `-test-slots` replaced by `-slots` → forced by C3.** C3 merges the flag into one production flag, which forces the edits in `farmkit.go:282`, `update_integration_linux_test.go:91` and `farmrun_integration_linux_test.go:885,889`. The `pair_integration_linux_test.go` call sites are forced by the signature change.
- **C5, dirty-parent wording moved to `finalize_dirtyparent.go`, ratchet 1819 → 1756 → forced by C1 and C2.** `PATTERN-file-length` forbids a ratcheted file from growing. The move offsets the added lines and lowers the entry as the rule requires.

**Decision → changes**
- G1 → C1. Placement on the farm uses the existing machine chooser, since the pre-verify's gate calls hold no parent lock; no new code.
- G2 → C2.
- G3 → C3, with C4 forced.

No change lacks a decision, and no decision lacks a change.

**Findings**

1. **LOW, class `scope`.** Location: `internal/landingshed/finalize_preverify.go:717` (`preVerify`). The entry asks the waiting run to merge the parent's head "into a scratch tree". The diff gates the task worktree that the lock-free merge leaves, and no `Added after Discussion` entry records the difference.
   - Evidence: decision-record `## Goal`, Idea bullet 1. `finalize_preverify.go:717-718` (doc: "gates the tree the lock-free merge left in the task worktree"). `_lym/landing/summary.md`, "Design decisions", first bullet.
   - Effect: the result matches what the entry asks for. The tree is the merge of the task with the parent's tip, the fixer works where the gated tree is, and nothing moves on the parent. So this is a deviation in method, not a missing decision.
   - Fix: either keep the code and record the choice as a parent ruling, or move the pre-verify to a separate scratch tree. Keeping it is recommended, because the fixer must work in the task worktree.

No tool calls made. No throwaway repositories created.
