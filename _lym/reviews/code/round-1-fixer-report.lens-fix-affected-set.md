Task: check that the fix covers every member of the sets behind F1 (stamp references) and F5 (the "one template" claims).

No findings.

- **F1 (stamp references):** a repo-wide grep of `internal/battencli/*_test.go` and `_lym/landing/summary.md` finds no remaining `stampRunningBuild`, `StampPath` or "Stamped copies" text. The only stamp mention left is `startguard_integration_test.go:34`, about a stale stamp, which is still true. The summary's design-decision bullet about the stamp helper is gone.
- **F5 (single-template claim):** the same grep finds no remaining "one template" or "builds no other" wording in the test files or the summary. The corrected comments are in `hubtemplates_integration_test.go`, `teardownpush_integration_test.go` and the summary's serial-phase bullet.

One thing the fix cannot cover: commit `3f2519be7`'s message still says "one hub template" and "the one alpha-beta template". It is history and was left alone, as it should be. The review named it, so the report should say it was left.

Findings I left unchecked: none. F2 and F3 are single-test changes, not sets. F4 is a decision-class finding and out of scope.

Calls made:
1. `grep` for stamp and stamped wording across the package tests and the summary — to confirm no stale references remain.
2. `grep` for "one template", "no other" and "alone" wording, plus `git log -1 3f2519be7` and a repo-wide grep for the old test name — to find leftover single-template claims and references to the renamed test; my context lacked the commit message and any non-test references.

No throwaway repositories were created.
