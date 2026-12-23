---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Applied the two identities as proposed, but the left-uncommitted line also drops a path that is clean in the formatted tree: judged on the fixer's tree alone, a formatting-only edit that the formatting removes failed the call with nothing to commit."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- F1: `formatFixerEdits` puts the committed files back when HEAD takes no formatting commit, and logs it.
  `Outcome.PutBack` in `internal/sourceformat/step.go` replaces `Step.putBack`.
- F2: `Step.PutBackUnasked` is exported, and `formatFixerEdits` calls it with the rewritten and the uncommitted files to leave.
  The method logs each note itself, so the caller logs only its error.
  On the unverified fact: `rustfmtEditionRuns` passes `--edition` and the files, with no option that limits `rustfmt` to them;
  `rustfmt` was not run, so whether it rewrites a module file stays unverified, and the put-back holds either way.
- F3: `settledTree` returns the fixer's tree and the formatted tree; the guards judge the first, as in the disposition above.
- F4: `settleLiveFixer` writes the formatted tree as the run's tree record when no finding ends the call.
- F5: reworded `earlierReplyLine` and the matching sentence in the change description.
- F6: `docs/languages.md`, `docs/overview.md`, `internal/gateslot/doc.go` and `internal/gateslot/keynames.go`
  say `gate.format` also covers the cold fixer's files.
- F7: added the sentences to `settleLiveFixer`'s docstring and the `# Card fixer` section.
- F8: reworded the comment on `CommitMessage`.

Test: `TestFormatFixerEdits_KeepsTheCardsWorkUncommitted` now also holds an uncommitted, already formatted file.
Red check: with the uncommitted files left out of the `PutBackUnasked` call, the test failed on `tidy.go` and on the dirty paths.

No test drives the put-back after a formatting commit that does not land, the guards over two differing trees,
or the tree record of a settled live fixer.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `format` field comment in `cardfixer.go`: fixed.
- fix-code-consistency, LOW, `rewriteTreeIdentity` docstring: fixed.
- fix-code-consistency, LOW, `formatKey` comment in `keynames.go`: fixed.
- fix-code-consistency, LOW, placement of the new sentence in `docs/languages.md`: fixed.
- fix-proposal, LOW, placement of the live-fixer sentence in `internal/gatecli/doc.go`: fixed.
- fix-proposal, LOW, placement in `docs/languages.md`: fixed, merged with the consistency finding.
- fix-proposal, LOW, a guard naming a path the formatting cleaned: fixed with the change under F3.

## Disputed

## Deferred

## Handed to the parent

## Rulings
