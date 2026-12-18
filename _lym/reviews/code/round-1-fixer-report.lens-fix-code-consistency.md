No findings.

Task: check the F1–F4 change set for stale siblings, cross-references and docs.

- **F3 doc set:** `internal/cleanupcli/doc.go:58-60` already says "On Linux", so it agrees with the platform-split remover. `internal/lymtemp/doc.go:39-41` describes the hand-off and a caller-supplied remover, and doesn't contradict a nil remover. No stale `ErrUnsupported` reference to the removed remover remains in `cleanupcli` or `lymtemp`. The `ErrUnsupported` hits elsewhere are all in `internal/proc` and `internal/battenshed`.
- **F1 test-name set:** nothing outside `_lym/landing/summary.md` still names `TestRemoveSubordinateTreeRemovesATreeTheUserCannot`, and the summary was updated to the new name.
- **Remover call-site set:** the only caller of the remover is `segments.go`, which now uses `subordinateTreeRemover`.
- **Platform pair:** the Linux and non-Linux files both declare `subordinateTreeRemover(context.Context) func(string) error`, so the signatures match.
- **F1 test coverage:** the three rows deleted from `sweep_test.go` are covered by the end-to-end test. The "remover fails" and "other error never reaches the remover" cases lose their own rows. That is a coverage choice the review asked for, not an inconsistency.

I created no throwaway repository.

Tool calls:
1. Grep for `ErrUnsupported`, `removeSubordinateTree`, the old test name, `subordinateTreeRemover` and `unshare` across `internal` and `docs`, to find stale references. My context didn't hold other files' contents.
2. Read `internal/lymtemp/doc.go:30-50`. Its content was not in my context.
3. Read `internal/cleanupcli/doc.go:52-66`. Its content was not in my context.
