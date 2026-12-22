```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the change set agrees with its surroundings (fix-consistency lens).

1. **LOW: D7, the new "Kept as one table" and "Goes" lists.**
   - Summary: the "origin record" group from the replaced list is only partly placed, so `ReadOriginForVerdict` has no stated fate.
   - Evidence: the old paragraph listed "origin record" among the tests that go unless unreached. The new lists keep `RemoteOnly` and `MarkBeamVerdict`, and neither list names `ReadOriginForVerdict` or "origin record".
   - Its cases are the `ReadOriginFor` subtest of `TestOriginRecordRules` (`internal/fabriccore/originrecord_test.go:41`); the function is at `internal/fabriccore/originrecord.go:24`.
   - The parent's coverage filter searched for `ReadOriginFor`, which does not match the function's name. Whether the kept tests reach it was therefore never shown.

2. **LOW: D4, `TestDropPairRunMail_InstalledDropper` moved to "With nothing in its place", against the D11 rows T1 and T2.**
   - Summary: the moved test lost its part.
   - Evidence: T1 takes "the three tier2 flows and the narrow tests they replace", and no flow replaces this test any more.
   - T2 takes "the tables over fakes, with the rest of `TestTeardown_CallSequence`; `TestCancelUnderWay`; the claim table; the `pairRemover` interface with …". This test is a run of subtests over an installed fake dropper, not one of those tables, and T2 does not name it.
   - Finding F10 raised the same kind of gap for `TestRemoveThrough_HandsTheRequestToTheOriginRemoval`, which T2 now names.

No other disagreement found. I compared these against their siblings:
- D3 step 4 with its criterion
- D5 with its criterion and rationale
- D9 with the C1 row
- D10 with D11's allowed edits
- D12 with Figures today and the tier2 constraint
- D2 with acceptance criterion 2 and the open risks

Tool calls:
- One call. It read the `ReadOriginFor` subtest, listed the functions of `internal/fabriccore/originrecord.go`, and searched the discussion files for "origin record" and run-mail mentions. My context held only the subtest's name, not the function it calls or any leftover mentions.

No throwaway repository was created.
