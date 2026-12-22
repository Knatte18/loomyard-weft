```yaml
lens: fix-code-consistency
outcome: reported
```

Task: I checked that the fix change set agrees with its surroundings, and that it covers every set behind the findings.

Findings whose set I left unchecked: none. F1 is a `decision` finding and outside this fix.

no findings

- **F2:** the description now names the new test file and the area it covers.
- **F3 and F4:** both `Merge danger` lines hold a single value, and all four named tests are listed.
- **F5:** no other rule, help text or doc refers to the removed sandbox confinement rule. The remaining `CategoryConfinement` uses belong to the config layers and `creelconfig`.
- **F6:** no other text justifies the orch exception by the orch running unconfined.
- **F7:** the other places that mention the marks (`internal/hubview/actions.go`, `internal/testkit/testmain/main.go`) still agree with the new comments.
- **F8:** `internal/shuttleengine` has no other literal that closes on a field's line.

Calls made:
- Grepped for tent mark names and descriptions, because my context did not show the other places that mention them.
- Grepped for "unconfined" wording, because the fixer's earlier search matched only "unconfined by design".
- Grepped for confinement rule references across code and docs, because the earlier search used narrower patterns.
- Read the comments around the mark uses in `testmain` and `hubview`, because I had not seen those lines.
- Grepped `internal/shuttleengine` for literals closing on a field line, because my context showed only the `codexengine` one.

I created no throwaway repository.
