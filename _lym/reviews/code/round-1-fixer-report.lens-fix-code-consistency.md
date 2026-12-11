Task: check that the round's change set agrees with its siblings, and rerun the search behind each set-based finding.

Findings whose set I left unchecked: none. I reran the searches for F1 (texts naming `lym selfreport create`), F7 (docs of what intake import and close do), F3/F4 (overview and summary claims) and F6 (`tentedHalt` and `HaltTented` docs).

no findings

- F1: every instruction text that tells an agent or orch to file with `lym selfreport create` now carries the tent board-note fallback. That covers `orch-role.md:179`, `role-findings.md:8`, `autonomy-kind-run-notice.md:21` and the reflection stencil's Steps 3 and 4. `docs/overview.md:706` only describes the verb and instructs no tented session. `tenter-network.md:149` already names the board note.
- F7: within plugins, contracts and docs, `plugins/ly/skills/board/SKILL.md:266` is the only text that says import comments on and closes the issue, and it now carries the tent caveat.
- F6: `mergeOnGitHub` has one caller, `finalize.go:706`, which runs only when `landing.merge` is set. The new halt at `finalize.go:585` covers that caller, so dropping the check and its doc sentence from `mergeOnGitHub` leaves no tented path that reaches it unguarded. The `tentedHalt` doc (`finalize_pr.go:172`), the `HaltTented` doc (`handback.go:86`) and the package doc (`doc.go:204`) still hold: each says only that the halt comes before the push or pull-request write. The summary's design-decision bullet was updated to match.
- F3/F4: `overview.md` no longer names the tented refusals, and the summary no longer claims it does.

Tool calls:
1. Grep for `selfreport create` without "tent": rerun of F1's set. My context held only the three sites the review named.
2. Grep for intake import/close doc wording and for tent-halt references: rerun of F7's and F6's sets.
3. Rerun of the `selfreport create` grep without `--include`, because the first grep returned nothing.
4. Grep for overview and summary intake mentions and `HaltTented` docs: checked the siblings of F3, F4 and F6.
5. Read `internal/landingshed/doc.go:198-212`: checked that the package doc's tent sentence still agrees with the moved halt. My context did not hold that file.

No throwaway repositories were created.
