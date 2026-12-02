---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed t.Setenv PATH change is wrong: a probe that cannot start codex does not settle auto to danger-full-access, it refuses the launch (internal/shuttleengine/codexengine/sandbox.go:78). Took the review's fallback instead: the doc claims the hook alone, and the test is renamed TestManifestEngines_CodexPrepareRunsNoHook."
---

## Changes

- F1 (`internal/shuttleparity/seats_test.go`, commit 78fe0c416): deleted `gateLayerRefusing`. The gate layer is `gateslot.ConfigTemplate()` unchanged, and `configengine.Set` over `gateslot.ConfigSpec()` at `LayerDefault` sets `refuse_raw` after the files are written.
- F3 (same file and commit): `TestSeats_CodexManifestHoldsClaudes` calls `t.Fatalf` when `refuseRawRowNames()` returns no rows.
- F2 (`internal/shuttlecli/manifest_test.go`, commit 20c27412e): dropped the three hand-written `codex.yaml`, Codex local and `claude.yaml` entries. `configengine.Set` writes them over `codexengine.ConfigSpec()` and `claudeengine.ConfigSpec()` on the worktree and local layers. A `_lym/.placeholder` entry lets `FindBaseDir` accept the anchor.
- F4 (same file, commits 20c27412e and ecc0ff219): the doc claims only the hook ran unrun, and the test is renamed `TestManifestEngines_CodexPrepareRunsNoHook`.

Red-checks, each run through `lym gate test` and restored, with the tree clean afterwards:
- `TestSeats_CodexManifestHoldsClaudes`: with the `Set` value emptied to `[]`, it failed at `seats_test.go:340` ("no seat's claude manifest holds the guard refuse-raw").
- `TestManifestEngines_CodexPrepareRunsNoHook`: with `sandbox_mode` set to `danger-full-access`, it failed on the missing `workspace-write` sandbox item.

## Self-check

- fix-code-correctness, LOW: the verb test was not red-checked after the setup moved. Fixed: red-checked as above.
- fix-consistency, LOW: the test name still claimed the probe. Fixed: renamed.
- fix-consistency, LOW: `newParityFixture` still hand-writes `codex.yaml`, `claude.yaml` and `language.yaml`. Deferred: the review did not flag them and the fix made nothing worse.
- fix-affected-set, LOW at most: the same leftover layers. Same disposition as the finding above.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

- The hand-written `codex`, `claude` and `language` layers in `newParityFixture`. They are the same kind of stand-in as F2. Closing them needs a decision from the parent to widen the scope beyond the review's findings.

## Rulings

None.
