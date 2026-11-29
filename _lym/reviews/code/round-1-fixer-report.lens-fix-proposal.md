```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that were fixed as proposed.

1. **MEDIUM**: the two new read-only-directory tests (the F4 and F9 proposals) fail on Windows and as root.
   - **Changed text:** the `permkit.Chmod(t, readOnly, 0o555)` block at the end of `TestSweepRunLog` (`internal/gateslot/runlog_test.go`), and `AFailedRemovalIsReturnedAfterTheOtherEntriesAreTried` (`internal/buildcache/gotrim_test.go`).
   - **Case:** under uid 0, or on Windows, a 0o555 directory does not block `os.Remove`. The removal succeeds, `err == nil`, and both assertions fail. Both are tier0 tests, so the whole tier goes red on such a host. The F9 block asserts `wantFiles-1`, which fails the same way.
   - **Evidence:** the repository guards exactly this elsewhere. `internal/burlerengine/parentreview_test.go:302-303` has `if runtime.GOOS == "windows" || os.Geteuid() == 0 { t.Skip("a read-only directory does not block writes on Windows or for root") }`. `internal/impactset/guardscan_integration_test.go:55-58`, `internal/vscode/keybindings_test.go:237` and `internal/frictionengine/reflect_unix_test.go:21` do the like.
   - **Fix:** add that skip to both. In `TestSweepRunLog` the read-only part needs to be a `t.Run` subtest, or sit last as it does now, so that the skip does not hide the earlier assertions' results.

2. **LOW**: the sentence the F11 proposal put in `_lym/landing/summary.md` ("Why the Go cache grows") has an ambiguous "that share".
   - **Evidence:** it now follows "The other 91% are trimmed builds…" and "Nothing in the gate's flags or environment prevents sharing…", so "that share" reads as the 91%. The intended referent is the 9% of untrimmed entries.
   - **Fix:** write "would let the untrimmed 9% be reused".

I found no breaking case in the other proposals I checked: F1, F2, F3, F5, F6, F7, F8, F10, F12 and F13.

Tool calls:
- One `grep` over `permkit.Chmod` users, their Windows and root skips, and the pattern docs' mention of Windows. My context held no other read-only-directory test to show the repository's convention.
