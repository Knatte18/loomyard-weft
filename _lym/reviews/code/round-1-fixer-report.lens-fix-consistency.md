```yaml
lens: fix-consistency
outcome: reported
```

Task: check the change set for stale twins and sibling text that disagrees with it (lens fix-consistency).

**Findings**

1. LOW. `internal/gatecli/counters.go` (`missingToolSkip`), its comment and `doc.go:549`: a missing-tmux skip wording is still not matched.
   - `internal/reedengine/stopserver_integration_test.go:22` prints `tmux not found: %v`, with no `on PATH`.
   - That is a twin of F1's defect: such a skip stays unrecorded as a tool skip, so it is neither rerun nor kept off green.
   - The new `doc.go` wording and `_lym/landing/summary.md` say the forms listed are "the forms the repository's own tests print".
   - The summary's claim is now true for every form F1 named, but not for this one.
   - Either widen the pattern or state in the summary that this form is out of scope.

Checked and consistent, no finding:
- **Doc text:** the `runFarm` doc, `farmRerunCause`, `doc.go:546-550` and the summary all say a passing attempt, as the code does.
- **`toolSkipLine`:** the signature change reaches its single caller, `run.go:786`, and no test calls it.
- **Skip wordings:** every tmux, sh and bash skip wording the grep found, apart from the one in finding 1, matches the new pattern.
- **`docs/gate-farm.md:160`:** it lists only the no-verdict rerun, as before this diff, and the review rejected that item.

**Tool calls**
- Grep of the repository for `not on PATH`, tool-skip and missing-program wordings outside the changed files, to find stale twins; my context held only the `gatecli` files.
- Grep for `no verdict` in `docs/*.md` and `doc.go`, and for skip wordings in `*_test.go`, to check the farm rerun list and the full set of skip wordings the pattern must cover; my context did not show them.

No throwaway repository created.
