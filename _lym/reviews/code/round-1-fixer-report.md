---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed argument unit drops a bare ( from the scan, so an open such as open('a(.txt', 'w'), denied before, would pass. The unit keeps the bare ( and adds the one-level balanced group beside it."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed words, any argument word ending in c, e, r or p, overstate the false deny: the pattern needs a single-dash flag word, so node server is not matched. The comments say single-dash flag word, and add E."
  - id: F5
    disposition: fixed-differently
    reason: "The proposed sentence fails TestNoDeniedRecovery_ScannedSurfaceHasNone, which reads the bare word python as an offered denied command. The sentence capitalizes the interpreter names and also names ruby -i."
  - id: F6
    disposition: fixed
---

## Changes

- F1 (`internal/shellguard/interpreter.go`): the `open` branch crosses one level of nested parentheses, counts an `r+` mode and accepts a shell-escaped double quote around the mode.
  The comments state that a deeper nesting passes.
- F2: `-E` counts as an inline script flag, and `ruby -i` clusters are refused, with `{"ruby", "-i"}` in the shell-edit row's `Forms`.
  The read-only write row shares the in-place match, so its refusal text and comments name `ruby -i` too, as does the shell-edit steer.
  The settings golden is regenerated.
  The unverified reader of `Forms` is `cmd/lym/norecoverydeny_test.go`: it needed no change, but it constrains how the edit directive may spell the refusals (F5).
- F3: the package doc and the row comment state that a piped heredoc is refused at the top level only.
- F4: the three comments name the false deny behind a single-dash flag word.
- F5: both engines' edit directives name `ruby -i` and the interpreter-script route.
- F6: `docs/overview.md` names the same refusals.
- `_lym/landing/summary.md` updated for the changes above; `lym loom validate-description` passes.

Red check: with the `open` branch, the `E` flag letter and the ruby alternative reverted, these rows of `TestRows_PatternsDenyAndAllow` ran and failed (tier 1):
`python_heredoc_opening_a_joined_path_for_writing`, `python_inline_script_opening_a_file_for_update`, `python_inline_script_with_escaped_quotes_around_the_mode`, `perl_feature_inline_script_writing_a_file` and `ruby_in_place_cluster`.
The breaks were restored and `git diff` was empty.

Gate: tier 1 over `./internal/shellguard`, `./cmd/lym` and `./internal/shuttleengine/claudeengine` passed with one test skipped.
Tier 0 over `./internal/editdirective`, `./contracts/stencils` and `./cmd/lym` passed with tests skipped.

## Self-check

- fix-consistency, MEDIUM, the change description was stale: fixed.
- fix-proposal, MEDIUM, the F4 comments overstated the false deny: fixed.
- fix-code-correctness: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
