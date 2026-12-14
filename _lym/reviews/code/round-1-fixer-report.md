---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The put-back is made as proposed, with three changes. It writes HEAD's filtered content (gitrepo.FilteredFileAt), not the raw blob of FileAt, so the repository's line-ending and smudge rules hold. It restores only files of a formatter's source extensions, so an edit another process saves to any other file during the run is not reverted. A successful put-back is logged and adds no note, because formatArrival.tell (internal/loomshed/formatgate.go:50) mails every note to the parent as a file left unformatted; a note is added only for a file that stays changed."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer report, code round 1

## What changed

- **F1** (`internal/sourceformat/step.go`): `Step.Run` puts back the source files a formatter rewrote unasked, before the early return and the commit.
  `docs/rust-hub.md` and the package doc say so.
  The reviewer's unverified point: the package's existing `Step` tests drive a stand-in `ruff` script, so no swap of the `formatters` map was needed.
  The two `AFileRewrittenUnasked…` rows of `TestStepRun` carry the coverage.
  Red-checked in tier 1: with the put-back call removed both rows failed on `b.py`'s content and the worktree status.
  With the source-extension filter removed both rows failed on a note about `notes.txt`.
- **F2** (`rustfmt.go`, `format.go`): the formatter registry gained a `runs` hook, and `rustfmt` runs once per crate edition.
  Manifests are decoded as TOML.
  The doc comment on `FormatterRustfmt` and the formatter row of `docs/languages.md` were updated too.
  `TestManifestEdition` became `TestRustfmtEditionRuns`.
  Red-checked in tier 0: with every file reading the root manifest, `AVirtualWorkspace_TakesEachMembersOwnEdition` and `AMembersEdition_BeatsTheRootPackages` failed.
  No `rustfmt` is on this machine, so no real run was driven.
- **F3** (`internal/gateslot/template.yaml`): the counter list, a `nextest` results line, the scoper row list, and the `diff_only` paragraph's scoper clause.
  `TestLoadConfig` in `internal/gateslot` failed on the branch before this round's changes to the tests, on three rows that still expected the old counter and scoper lists.
  Those expectations are updated; the unknown-scoper row now uses `ruby`, since `rust` is a known scoper.
- **F4** (`docs/rust-hub.md`): the doctest bound, and the opening sentence narrowed.
- **F5** (`farmroute.go`, `placement.go`): the cause and the two comments.
  The reviewer's unverified point: `farmroute_test.go` asserted the old cause text and is updated.
  A `placement_test.go` row name that carried the old meaning is renamed.

The changed packages passed `lym gate test --guards`, and `internal/sourceformat` passed its tier 1 tests.

## Self-check

All three forks returned a report.

- fix-code-correctness, LOW, the put-back reverts any tracked file dirtied during the run: fixed (source files of a formatter's language only; a source file another process edits during the run is still reverted).
- fix-code-correctness, LOW, the unquotable-name note says no file of the language was formatted: fixed.
- fix-code-correctness, LOW, stale `formatStepOf` comment: fixed.
- fix-code-consistency, MEDIUM, `FormatterRustfmt` comment still names one manifest edition: fixed.
- fix-code-consistency, unchecked sets: `docs/languages.md`'s formatter row was stale and is fixed.
  The `# Format step` section of `internal/loomcli/doc.go` still holds, and a grep of `README.md` and `docs/overview.md` found no conflicting claim.
- fix-proposal, LOW, a successful put-back is mailed to the parent as a failure: fixed.
- fix-proposal, LOW, the `diff_only` paragraph names the `none` scoper alone: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
