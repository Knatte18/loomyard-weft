---
dispositions:
  - id: F26
    disposition: fixed
  - id: F27
    disposition: fixed
---

# Round 3 fixer-report

## Changes

- **F26** (fixed, `_lym/plan/02-workspace-builder-seam.md`).
  Premise checked: `ignoredWork` expands a wholly ignored directory only when a written path sits under it (`internal/fabricengine/clone.go:1174`), and `lymWrittenInPrime` takes the editor paths that card 2 moves to the builder (`clone.go:1078-1081`).
  - Added `internal/fabricengine_test#TestCloneOneURL_JoinsTheNamespacedHub` under **Edit:**.
  - The `leaveLymsIgnoredFiles` paragraph now says the `IgnoredFilesBesideTheOnesLymWrites` row wants `ignored files in <prime>: .vscode/, secret.env`, and that its foreign-file assertion moves to `TestCloneReset_CountsTheEditorFilesAsLyms`.
  - `TestCloneReset_CountsTheEditorFilesAsLyms` gains a step with `&Workspace` installed: it adds `.vscode/launch.json` and asserts that the clone refuses naming that file and neither editor file. It then removes the file and runs the passing clone.
- **F27** (fixed). Each replacement states a fact I read in the code.
  - Card 3: the Unverified and fallback sentences are replaced with the heddle state that fails the seam. `Render` reads a file target's path before the held check and the exclude switch (`internal/heddleengine/render.go`). `Made` and `TookIn` return that error (`seam.go:33-35`, `68-69`). `AGENTS.md` is a re-render path of the claude-file target (`target.go:78`).
    The clone's tracked directory and the red-checks stay named as unverified.
  - Card 2, old line 171: no settings state fails `Build` once `Check` passed (`internal/vscode/workspace.go:38-40`, `89-92`), so the two build wraps have no test.
  - Card 2, old line 177: the test pushes the records store as `pushRecordsStore` does (`clone_singlerepo_integration_test.go:52`), through `internal/gitkit`, which `internal/ideengine`'s tests already import.
  - Card 2, old line 189: `hubWorkspaceFolders` lists a pair with no readable record as no beam (`hubworkspace.go:442-448`), so the check's `CodeLauncher` assertion is what holds the rule.
  - Card 2, old line 191: the review marked the `vscode.WriteConfig` step unverified. I read it, so the card states it as fact: `writeSettings` returns `ReadFile`'s error for a directory (`internal/vscode/config.go:110-111`), and `seed` writes the config before it regenerates (`internal/ideengine/spawn.go:125`, `136`).
- Self-check fixes:
  - Card 3 now limits the `CLAUDE.local.md/` origin to failing-seam clones. A healthy-seam clone clones an origin without that file.
  - Card 2's reason for `checkPrimeSettingsReadFailure` installing the builder now says that its assertions hold trivially with no builder.

Validation: `lym loom validate-plan` returns `ok: true`.
Its one finding is informational and about card 10 (`hubWork.all`), which this round did not touch.
No test was run and none was red-checked, since this round changes plan text only.

## Self-check

- fix-consistency, MEDIUM, card 3 put the `CLAUDE.local.md/` origin on every clone, which would also fail the healthy row: fixed.
- fix-consistency, LOW, card 2's stale reason for `checkPrimeSettingsReadFailure` installing the builder: fixed.
- fix-claims: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
