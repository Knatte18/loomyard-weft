```yaml
lens: fix-affected-set
outcome: reported
```

Task: the fix-affected-set lens, checking that the fixes cover every member of each finding's set.

**Findings left unchecked:** none. F1, F2, F11 and F16 were searched, with F12 sharing the F16 search. F4 and F13 were judged from context: both compose functions have posix, pwsh and unresolvable rows, and all four `session-*.json` recordings were re-recorded.

**no findings**

- **F1:** across the branch diff of the tier-0 reedengine tests, the only added fake-answer line left is the `list-panes` answer in the `listreconcile_test.go` row loop, which now serves the failure-injection rows. `serverpanes_test.go` builds parsed values and no longer fakes a listing. `generation_test.go` shows no diff against the base. The search matched call names and listing-shaped literals only, so a hand-written answer in another form could be missed.
- **F2:** the removed `reedcli` assertions I read (placement and retile, lifecycle, the add `--if-absent` refusal) moved to another step or test. The removed `WarmAddIsUnchanged` control checks overlap `AddsKeepEverySessionPane`, which asserts the pane count and each strand's liveness on a live session. The output was truncated before I could read the whole warm-path hunk and the selvage-keepalive hunk.
- **F11:** the search showed no other doc list of `lym beam` verbs that lacks the two hidden ones; `internal/beamcli/doc.go` already names them.
- **F12 and F16:** the remaining "Slack toggle" wording found is about the Slack-only lines and verbs, and the shared sites the review named are reworded.

**Tool calls:**
1. Diff of added fake-answer calls in the reedengine tests, for F1; my context lacks the branch diff against the base.
2. Grep for Slack-only toggle wording, for F12 and F16; my context holds only the named sites.
3. Grep for hidden beam verb and bar descriptions, for F11; my context lacks a repo-wide list.
4. Removed assertion lines in the `reedcli` test diff, for F2; my context shows only the two smoke steps.
5. Diff stat and added listing literals in the reedengine tier-0 tests, for F1, to catch rows that call 1 could not match; my context lacks them.
6. Diff hunks of four `reedcli` test files, for F2, to see where the removed assertions went; my context lacks them.

No throwaway repository was created.
