```yaml
lens: fix-consistency
outcome: reported
```

Consistency check of the fixer's change set (read-only). Findings:

1. LOW: `internal/fabricengine/clone_adopt_test.go:201`, the doc comment of `TestCloneHub_AnchorAdoptPath`.
   It still says "A re-clone with a matching --subpath succeeds", and line 202 says "Neither writes a marker on the board".
   The F4 cut removed the matching `--subpath` clone from that test, so both lines claim a second case that no longer runs.

2. LOW: `internal/fabriccli/hubmutation_integration_test.go:6`, the file header.
   It still says "A pair that vanished mid-walk is not a failure".
   The F4 cut removed the `ReconcileDoesNotFailOnAPairThatVanishedMidWalk` step, and nothing left in that file mentions a vanished pair.

3. LOW: `internal/fabricengine/onerepository_lifecycle_integration_test.go:386-387`, the doc comment of `TestOneRepositorySecondMachine_AdoptPullAndReplay`.
   It still says the rows "also reach the checkout's fetch and the records push".
   The F4 cut removed the `PushWeftLandsInTheNamespaceAndAddsNoCodeRef` row, which was the records-push row. The remaining `oneRepoPushRecords` call at line 411 only sets up another row.

4. LOW: `internal/fabricengine/anchorchange_integration_test.go:2`, the file header.
   It says "It tests the move, every refusal, ...".
   The F4 cut removed the link-target and other-target refusal rows, which are now held by core rows and `add_anchor_integration_test.go`, so "every refusal" no longer holds.

Tool calls:
- Grep of the header comments in the trimmed test files: the parent had read only spans of most of them.
- `git show 5f9dda8db` and a grep for removed test names in `internal`, `pattern` and `docs/*.md`: the later commit's files and any remaining references were not in context. No remaining references turned up.
- The doc comments of the trimmed tests, the `hubmutation` header and the uses of `oneRepoPushRecords`: those lines were not in context.
