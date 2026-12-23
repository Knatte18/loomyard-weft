```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings and covers each finding's whole set.

Sets left unchecked: F6, only for injection points that are function parameters or struct fields outside `Teardown`.

**MEDIUM: `_lym/landing/summary.md`, the new "Production code" sentence "Injection points that only the removed tests varied are gone too", and F6's coverage.**
The sentence is false, and F6 covered only the four members the review named.
The `Teardown` fields `battenRecord`, `removeRecord` and `landingStands` were assigned only by removed tests, and all three still stand:

- At `50dcbeaf6`, `teardown_test.go:254` assigns `battenRecord`, `:260` assigns `removeRecord` and `:429` assigns `landingStands`.
- No current test file in `internal/pairteardown` assigns any of the three, and `export_integration_test.go` has no setter for them.
- Production still sets them as seams (`teardown.go:240`, `:264`, `:277`), and `Run` still guards `t.removeRecord != nil`.

The review's reason for F6 was that no kept test uses these injection points, and that applies to these three too.
`reviewing` is also varied by no test, but I found no removed test that assigned it, so it is outside the set.
Either inline the three fields and drop the nil guards that only exist for them, or narrow the sentence to the four removals made.

I found nothing else stale: the `InstallRunMailDropper` caller and doc mentions still agree, and no other doc refers to the changed symbols or the study's old status.
I created no throwaway repository.

Tool calls made:
- Listed `Teardown` fields that no current test varies, because my context did not show all the test files.
- Searched code and docs for references to the changed symbols and the study, because my context had no repo-wide search of them after the fix.
- Searched `50dcbeaf6` for assignments to the four unvaried fields, because my context did not show the removed tests.
