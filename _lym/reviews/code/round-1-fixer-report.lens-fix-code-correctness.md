```yaml
lens: fix-code-correctness
outcome: reported
```

**No findings.**

- **`runsHubRegistrations` initialiser**: `pairs` and `worked` are declared inside the loop body, so each `Build` closure captures its own state. Package-level initialisation order resolves `runsHubStartStates` and `leftOutMemberSlugs` before it. The 13-slug state is built with `append` onto a fresh `[]string{"one","three"}`, so it shares no backing array with `leftOutMemberSlugs`.
- **Lookup keys**: I checked every `newRunsFixture` and `newQueueHub` call in the grep output against the list. Each one has a matching entry.
  - Worked states, all present: `[one]`, `[one two]`, `[one two three]`, `[one two three four]`, `[one three]`, `[one paused moved decided five six]`, and the 13-slug state.
  - Unworked states, all present: `[one]`, `[one two]`, `[one other]`, `[one two three]`.
  - `newQueueHub(t)` with no slugs goes through `newParentFixture`, not `newRunsFixture`.
  - The gate run covered only `LandsABatch`, `LeavesOutAMember` and `WriteLedgerLanding`. The `parentpush` and `landlocally` states are covered by this read, not by a run.
- **Signature change**: `runsHubRegistration` now takes `tb` first. Its only caller, `newRunsFixture`, was updated. A missing state calls `tb.Fatalf` with the list to extend.
- **`left` in the leave-out test**: `slices.Clone(leftOutMemberSlugs)` keeps the later `left = append(left, "elsewhere", "blocked")` from mutating the package variable, which other parallel tests also use.
- **F2 assertions**: `third` is read after the leader's `requireDone`, the same point where the old `q.rev("HEAD")` read it, so it is the chain tip. The recorded and landed lists and the `wantRow("three", third)` row are exact equality checks. The assertions fail if the tip member's commit or row is wrong, and the gate run passed.
- **Not red-checked**: the F2 assertions have no break-and-fail check, so the claim that they fail with the defect in place is unproven. The rubric does not make that a finding by itself.

Throwaway repositories created: none.

Further tool calls made: none. My context already held every file and the grep of call sites.
