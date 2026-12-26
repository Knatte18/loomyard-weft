# Delete studies' raw data and have new studies commit none

`docs/research` held mostly raw data and one-off scripts behind the studies' reports.
They took space in every checkout and filled text searches.
This change keeps the reports, deletes that material and tells the writer of a new study to commit none.
It covers finished studies and open ones alike:
an open study keeps a file only when its open question needs it.
The tracked files under `docs/research` go from 1,871 files and 55.5 MB to 280 files and 4.0 MB.
Git history still holds everything, so the repository's own size does not shrink.

## The cleanup

- The deleted files include tables, logs, captured prompts and reviewer output, scripts, probe programs and tests.
  Some of them are markdown.
- Reports that pointed at a deleted file have been reworded to stand without it,
  many of them naming `81f3798b9`, the base of this change, as the last commit that held the data.
- The only files left under `docs/research` that are not markdown are the `reed/typing-lag` tests,
  which that open study still needs.
- The allowlist entries for the deleted probe programs are removed from `cmd/lym/hermeticenv_test.go`,
  `internal/fslink/linkcalls_enforcement_test.go` and `internal/lymcwd/enforcement_test.go`.
- `internal/lymcwd/docslink_test.go` no longer skips the links of markdown under a study's `data/` directory,
  because no such directory is left.

Loosened-Check: `TestEnforcement_MarkdownLinks` — its subtest
`research study data at any depth is skipped while the report itself is scanned` is removed
with the skip it covered, so more links are checked — no study `data/` directory is left under `docs/research`.

## New studies

- `darn-fragment-report.md` has the report carry its own figures and say how each was measured.
  Raw data, extracted tables and one-off scripts stay under `.scratch/` and are not committed.
- A program the operator runs that has to be built, such as a Go probe, cannot be built under `.scratch/`.
  With a parent to ask, the writer commits it for the operator's run and deletes it once the output is in.
  With no parent, the writer commits no program and the report names the runs as not yet made.
- `retro-template-task.md` sends the retro scripts' output to `.scratch/retro`
  and has the report copy the figures it uses.
  The assertion in `internal/retroengine/retro_test.go` follows.

## To check

- `contracts/stencils/darn/darn-fragment-report.md`, the operator-run passage:
  check that a program that needs a build is never sent to `.scratch/`, where building is banned.
- `docs/research/codex/v2/codex-v2-p1-bench-2026-10-27/report.md`:
  check that it quotes the text of reading block v2, which was otherwise lost with the deleted `block-v2.md` files,
  and that the other bench reports that rely on the block link to it.
- Not run: `TestHermeticGitEnv_GitSpawningPackagesHaveTestMain` in `cmd/lym`, whose allowlist this change edits.
  Run it with `go test ./cmd/lym -run '^TestHermeticGitEnv_GitSpawningPackagesHaveTestMain$'`.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
