```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F9, F10 and F11 as the fixer applied them.

no findings

- F9, the auth row: the row fits the code path. The hook stderr reaches `mapPlainPushError`, where `authRefusalTriggers` match "Permission to" and "denied to" before the rejection triggers. The fixer's red-check also showed that removing the `OutcomeAuthRefused` case in `executor.go` turns the row red, with class `other` in place of `auth`.
- F11, the gone row: the real-replayer coverage the fix relies on exists. `TestPush_BoardReplay` is at `internal/boardengine/pushreplay_integration_test.go:42`, and its subtest `AnEntryNotEndedWritesAGoneRecordAfterTheBackoff` is at line 233. No `.go` or `.md` file still references `emptyRunLedger`, `installEmptyRunLedger` or the removed gone row. This was a grep for those names only, so a prose "gone" mention elsewhere in the docs is unchecked.
- F10, the comment edits: each edit only removes a claim about test use, so no code behaviour changes. One residue is outside this change: `addBeforeWeftReplaceHook`, `scratchBeforeLinkHook` and the other hooks now have no setter in any test, so they may be dead production seams. The review did not ask for their removal, and the fix did not make them worse.

Calls made:
1. `grep` in `internal/boardengine/pushreplay_integration_test.go` for `TestPush_BoardReplay` and the gone subtest, to confirm the test F11's fix points to exists. My context held only the reviewer's citation of it.
2. `grep -rn` over the repository's `.go` and `.md` files for `RecordsBranchGoneFromOrigin`, `emptyRunLedger` and `installEmptyRunLedger`, to find leftover references. My context did not cover files the fixer never opened.

I created no throwaway repositories.
