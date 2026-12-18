```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I found what calls, reads, asserts or describes it, and checked whether the diff left any of it wrong.

**Affected set per change**

- **`refuseRunSettingsCaller` gains a `profileAlone *profileWrite` parameter.** It has one caller, `prepareEntrySettings` (`internal/boardcli/runsettings.go:114`), which the diff updates. Covered.
- **`prepareEntrySettings` now lets a profile-only change from a non-orch run session through when the board's sandbox permit admits it.** It is reached from the `promote --account` path (`cli.go:267`, account only, so the new branch is never taken), `upsert` (`cli.go:703`), `upsert-batch` (`cli.go:781`) and `merge` (`cli.go:1190`). All four build the board with `cfg.SandboxOwnerRun` from `sessionOf` (`cli.go:191`). Covered.
- **New `Board.SandboxOwnerRun` and the reworded `Config.SandboxOwnerRun` / `sandboxOwnerRun` docs.** Readers are `checkTaskCreation` in `taskguard.go:157-191` (unchanged) and `refuseSandboxProfile`. The `boardengine/doc.go:441` line is added. Covered.
- **The new refusal message** naming `beam.autonomy` through `configengine.KeyName`. It is asserted in `verbs_test.go:1450`. PATTERN-config-key-names is met. PATTERN-refusal-way-forward binds only webster, shed and loom, so it does not apply to boardcli; the message carries a way forward anyway. Covered.
- **The sandbox permit now covers a task's profile as well.**
  - `internal/sandboxhub/doc.go:9` is updated.
  - `internal/boardcli/doc.go:79-80` is updated.
  - `plugins/ly/skills/board/SKILL.md:154-155` is not updated. Finding 1.
  - `docs/overview.md:1287-1289` and `docs/overview.md:453` are not updated. Finding 2.
  - `contracts/stencils/loom/loom-fragment-run-limits.md:20-22` and `:26` cover task creation and hub-wide config only; they make no claim about profiles. Covered, nothing stale.
  - The `docs/overview.md:2788` table row (`profile-or-project` … `beam.autonomy` | operator | operator) agrees with the new refusal. Covered.
- **Test doc of `stepRunSettings`** (`verbs_test.go:1261`) is updated. Covered.
- **Declared PATTERN changes:** none are declared and `PATTERN.md` is not touched. Nothing to check.
- **Commit message** (`80c06524`): it carries no `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailer, and none is needed. The task is an enhancement, not a bug fix, and no check was loosened. Covered.

**Findings**

1. **MEDIUM, consistency.**
   - Location: `plugins/ly/skills/board/SKILL.md:154-155`.
   - Summary: the board skill tells a run session it may only "write the hub-wide config and create tasks of a hub its own hub lists in `creel.sandbox_hubs`". It leaves out the new profile write. The writer agents this task serves read this skill, so they will not learn that they may set a task's profile on a sandbox hub.
   - Evidence: `SKILL.md:154-155` against `internal/sandboxhub/doc.go:9` (diff) and `internal/boardcli/runsettings.go:184-185`.
2. **LOW, consistency.**
   - Location: `docs/overview.md:1287-1289` and `docs/overview.md:453`.
   - Summary: both overview passages list the writes a sandbox owner's run sessions may make on a listed hub (hub-wide config, creating tasks, pause, resume and revive). Neither lists setting a task's profile, though the diff added it to the same list in `sandboxhub/doc.go`.
   - Evidence: `docs/overview.md:1287` and `docs/overview.md:453`.

Outside this lens, for the handler: a run session on a sandbox hub may now set a profile whose blocks set the `beam.triage_*` keys. The settlement table row `profile-triage-keys` (`docs/overview.md:2789`) assigns that step to the orch. The board entry refuses only `beam.autonomy`.

I created no throwaway repositories.

Tool calls:
1. Grep of the Go and markdown sources for prose stating a run session's profile or sandbox rule. My context had none of the docs or stencils outside the diff.
2. Grep for files under `contracts`, `plugins`, `docs` and `pattern` that mention `sandbox_hubs`, and for their profile lines. My context lacked the docs that list sandbox writes.
3. Grep of the sandbox lines in those stencils and docs, to find each list of sandbox writes.
4. Read of `SKILL.md:150-158`, `overview.md:1284-1292`, `loom-fragment-run-limits.md:16-28` and the overview's profile-refusal rows, to judge each list against the diff.
