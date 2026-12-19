```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the fix change set.

**Sets left unchecked:** F7, data-only wrappers other than the four the review named. I searched only for references to the four deleted types, not all the types in `fakes_test.go`.

**Finding**

1. **LOW**, F2's fix (`codexengine/hookcmd_test.go`, shared stand-ins in `pythonGuardCases` and `creelCases`): the same defect remains in the sibling table in `claudeengine/hookcmd_integration_test.go`, where parallel rows still write an executable and then run it.
   - `pythonDenyRows` writes `lymPath` inside each `Python_` row (lines 629-638). It is the direct twin of the codex python rows the fixer chose to fix.
   - `newTurnHookFixture` writes `turnhook` and `lym` (lines 184-185) and is called inside each `TurnHook_` row (lines 364-365).
   - The `Recording_FailingDateAppendsThePayloadWithNoTime` row writes a `date` stub (line 282).
   - The same file states the rule these rows break, at lines 402-403: "a parallel test's fork could otherwise inherit the open write and fail the stub's exec with ETXTBSY."
   - These lines are outside the review's F2 location. The fix did not make them worse.

The other sets agree with the fix:

- **F7:** no `.go` or `.md` file outside the record directories still names `failingPartEngine`, `undismissableEngine`, `twoKeyEngine` or `dialogReed`.
- **F8:** `flow_test.go` no longer assigns any field of `runner` or `run`.
- **F1:** the only other use of `gateRepromptText` among the gate tests I checked is in `gate_test.go`, which builds capture sequences from it, so the new assertion has no twin to update.

I created no throwaway repositories.

Tool calls:

1. Grepped the repository for the four deleted type names, because my context did not show references outside the edited files.
2. Grepped `writeExecutable` in both engines' tests, because my context showed only the codex hook table.
3. Grepped `flow_test.go` for field assignments and the gate tests for `gateRepromptText`, because not all of those files were in context.
4. Read spans of the claudeengine hook test with `awk`, because its stub-writing rows were not in context.
5. Listed its row and fixture call sites, to confirm the writes happen inside parallel rows.
