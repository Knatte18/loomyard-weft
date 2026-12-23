```yaml
lens: fix-code-consistency
outcome: reported
```

Task: the consistency lens over the fix change set.

**Unchecked sets:** none. I searched for stale wording around the unrun-tests record, the research outcome lines and the Describe reviewer's description. I found no caller, test or cross-reference left on the old behaviour.

**Findings**

1. **MEDIUM: the new wording promises more than the record holds.**
   - Changed text:
     - the `UnrunTests` field comment in `internal/landingshed/describe.go`: "the changed tests that no passing verify call has run"
     - the `DescribeTable` paragraph in `internal/landingshed/doc.go`
     - the `Describe` bullet in `docs/overview.md`
     - the new source line in `landing-template-describe-review.md`
     - the `unruntests.go` header: "none ran since"
   - `RecordUnrunTests` replaces the record with whatever the latest recording pass names, even if an earlier pass ran a named test. A Code-Burler fix round after the guard pass is one example.
   - The new `passedVerify` comment in `weaverengine/verify.go` also states that a test run only in a tier skipped as already green stays listed.
   - The accurate statement is the one in `landing-template-describe.md`: "a passing verify call left unrun and no later one ran". Use that form at these sites.
   - The reviewer's new check 5 enforces the list as written.

2. **LOW: tests in a module's root directory are never taken off the list.**
   - Changed text: `WithoutPassedTests` and `passedInDir` in `internal/gateslot/unruntests.go`.
   - For a root package, `unrunEditedTestLines` writes the directory as `.`. No import path equals `.` or ends in `/.`, so its passed tests stay listed.
   - This contradicts the docstring, "without the tests log shows as passed in their package".
   - The same suffix match can also go the other way: a directory `lib` matches `.../other/lib`. The review's `fix` asked for this suffix rule, so I note it without rating it separately.

No throwaway repositories were created.

Tool calls made:
- grep for record and outcome wording across `internal`, `contracts` and `docs`, because my context held only the edited sites.
- grep for descriptions of the Describe reviewer and the "not run" wording in specs and stencils, because I had not seen the other sites.
- grep for verbose or JSON flags, to see whether passing tests reach the log, because my context did not show how tier commands are built.
- grep of the gate's `template.yaml` and tier code for `go test`, for the same reason. The tiers use `go test -json`, and the log already in context shows the `--- PASS` lines.
