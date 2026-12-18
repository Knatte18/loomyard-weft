```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

I covered F1, F2 and F3; no set was left unchecked.

- **F1:** a repo-wide grep for `gotoResumeWayForward` and `gotoResumeStep` finds no stale `gotoResumeWayForward` outside `finalize_dirtyparent.go`. Inside that file every old use is replaced, and the constant itself is deleted.
- **F1:** the landing text at `verifygate.go:630` now passes `"run "+gotoResumeStep(producer)`, so it renders the same string `verifygate_test.go:301` asserts: `then run "lym loom goto --to Finalize" and "lym loom resume" in the task worktree`.
- **F1:** the dirty-parent texts are unchanged, since `gotoResumeStep(finalizeName)` equals the old constant's value. `finalizeName` is `"Finalize"` (`finalize.go:47`). The tests `finalize_test.go:606` and `finalizeguard_test.go:25` assert `lym loom goto --to Finalize`, which still holds.
- **F2:** `grep` of `_lym/landing/summary.md` for "Publish" and "landingshed" finds no leftover Publish claim. The Design decisions line now reads "Every caller passes Finalize".
- **F3:** the same grep finds no leftover `landingshed` blast-radius text. `lym loom validate-description` returned `ok: true` earlier.

Other `lym loom goto --to` sites outside `landingshed` build their own wording from other constants. They are outside F1's set, which is the `landingshed` package.

Calls made:
1. Grep for `gotoResumeWayForward`, `gotoResumeStep` and `lym loom goto --to` across `internal` and `docs`: my context lacked a repo-wide view of other users and tests of the wording.
2. Grep of `summary.md` for "Publish", "Finalize, " and "landingshed": my context did not show the file's state after the edits.
