---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1 (`71f8a739d`): `amendCommandPattern` in `internal/shellguard/amend.go` reads the value of `-C` and `-c` as an argument word, quoted forms included.
  It also reads the value of `--git-dir`, `--work-tree` and `--namespace`.
  Beyond the proposal, those long flags take their value after `=` too, since `--work-tree="/x y"` passed otherwise.
  Added deny rows to `TestRows_PatternsDenyAndAllow` and regenerated the settings golden.
- Self-check (`0b91d3b1d`): added `--config-env` and `--attr-source` to the pattern with a deny row each, stated the double-quoted-script limit in the doc comment, and regenerated the golden.
- The fact the `fix` named as unverified holds: the argument pattern works inside the single- and double-quoted `bash -c` scopes, with a deny row for each, and every existing allow row still passes.
  Inside a double-quoted script only a single-quoted value is read; an escaped double-quoted one passes, as before.

Red checks, all at tier 1:

- The F1 rows for a quoted `-C`, a quoted `-c`, a set-apart `--git-dir`, a quoted `--work-tree=` and a quoted `-C` in each `bash -c` scope failed with `denies ... = false; want true` before the pattern change.
- The `--config-env` and `--attr-source` rows failed the same way with the two names removed from the pattern.

`lym gate test --tier 1 ./internal/shellguard ./internal/shuttleengine/claudeengine` passed after the last change.

## Self-check

- fix-code-correctness, LOW (the doc comment overclaimed quoted values in a double-quoted script): fixed.
- fix-affected-set, LOW (`--config-env` and `--attr-source` values missing): fixed.
- fix-consistency: no findings.
- fix-proposal: no findings.

Two lenses noted, outside this change set and not as findings, that the publish row's `git push` pattern in `internal/shellguard/rows.go` reads `-C` with the bare-word pattern and has no `-c` form.
By the pattern, `git -C "/x" push` and `git -c k=v push` pass it; neither was run, and it was left unchanged.

## Disputed

## Deferred

## Rulings
