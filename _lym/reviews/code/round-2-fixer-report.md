---
dispositions:
  - id: F1
    disposition: fixed
---

## What changed

**F1 (commit 98100f3a5).**

- `internal/shellguard/rows.go`: `Rows` adds the foreign-script row only for a language row with a source extension; its doc comment and `pythonRefusal` say so.
- `internal/shellguard/rows_integration_test.go`: the no-foreign-script loop now renders the `none` row beside the zero row.
  The claiming-hub and no-foreign-interpreter ruby rows gained `source_extensions: [.rb]`, without which they would render no row.
- Reworded texts: the shellguard doc, `docs/languages.md`, both guard paragraphs of `docs/overview.md`, the `deny_python` template comment,
  `internal/languageconfig/doc.go`, the configcli help line (with its missing space), and the row-adding comments in the claude and codex engines and `shuttleengine.Config`.
- `settings-golden.json` regenerated, with `lym gate test --host local`: an `-update` run on the farm passed without writing the file back.
- `_lym/landing/summary.md`: states that the `none` row adds no row; `lym loom validate-description` passes.
- The review's unverified point is false. The template's scoper is `none`, so the claude and codex `Prepare` tests resolved to the `none` row, not `go`.
  Their gate seeds now set `scoper: go`, keeping their assertions that the hub's row reaches the launch.

**Red-checks.**

- With the guard in `Rows` put back to `language.Name != ""`, `TestRows_PatternsDenyAndAllow` failed on the `none` row rendering `foreign-script`.
- With `LoadLaunchGuards` dropping `Language`, `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch` failed (13 Bash denies, want 14)
  and `TestPrepare_InstallsGuardsFromItsInputs` failed on the launch line of its seeded rows.

Both breaks were restored and `git diff` was empty afterwards.

**Gate finding after the first report (commit dffa1ea19).**

- The verify command failed on `TestCLIForm_EveryCommand`: F1's rewording put the `lym config` help at 2021 bytes, over its 2000-byte cap.
  The help line in `internal/configcli/configcli.go` now reads "bar non-python source scopers, drops its notice; from prime:".
- `lym gate test --tier 1 ./cmd/lym` then passed every test.
- That call reported a cost finding, which is open: `cmd/lym` took 44.9 and then, on its own, 48.4 CPU seconds against a baseline of 12.4.
  The verify log holds no such line.
  The slowest tests in the log compile or analyse whole binaries, and this branch's only `cmd/lym` edit changes two lines of a test and adds no test.
  The cause is not measured, so no baseline raise was made.

## Self-check

The four fork findings below, merged across lenses, were fixed, each in its own commit.

- S1, fix-code-consistency and fix-proposal, MEDIUM: the run-limits stencil still claimed the refusal for every hub. Fixed (d41a5de3e).
- S2, fix-code-consistency, MEDIUM: the `unrowed_script_interpreters` comment in `languages.yaml` claimed every run session. Fixed (906f4e67a).
- S3, fix-code-correctness, fix-code-consistency and fix-proposal, LOW: `docs/languages.md` named `script_interpreters` as the one list read from the hub's row. Fixed (0aa3c4eaf).
- S4, fix-code-correctness, fix-code-consistency and fix-proposal, LOW: the sentence in `internal/languageconfig/doc.go` put the session under a scoper instead of a hub. Fixed (6275e6deb).

## Disputed

## Deferred

## Handed to the parent

## Rulings
