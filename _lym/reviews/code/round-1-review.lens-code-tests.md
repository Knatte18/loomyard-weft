```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds that broke before or guards something critical, find the test that would catch its break, and check for narrow tests that one broad test could hold.

**Critical behaviours and the tests that pin them:**
- **None qualify as critical.** The verb only reads: it reads the event record and the board and writes nothing (`internal/reportcli/digest.go:154`, help text "writes nothing"). A wrong digest lands no code, loses no data and corrupts no record or run state. Nothing in the range says any of this broke before: the commit messages in `git log 7c522b881..HEAD` carry no `Root-Cause:` trailer.
- **The record's acceptance criterion has a test.** It asks for a tier0 reportengine test that builds a digest from a fixture record and board, with the landed, halted, chosen-and-why and waiting parts and the predates-record note. `TestComputeDigest` covers it (`internal/reportengine/digest_test.go:234-325`, with `tiergate.Require(t, 0)` at line 235). It has rows for "span inside the record", "span reaching back before the record" and "empty record".
- **The kind constants (`internal/hubevents/event.go:37-61`) have no test.** They are a fixed const block with no behaviour, so no test is owed.
- **The `--since` forms and refusals are covered in two places.** The refusals are rows in the existing `TestReportVerbs_RefuseBadFlags` table (`internal/reportcli/cli_test.go:51-53`). The accepted forms are in `TestParseDigestSince` (`cli_test.go:100-128`). This is not a critical behaviour.

**Test-economy check:**
- **`TestParseDigestSince` is not redundant.** It tests an unexported helper. The public-surface test `TestReportVerbs_RefuseBadFlags` covers only refusals, not the accepted values or the 12h default. So no existing test covers what it pins, and it follows the existing `TestParseTimingOptions` (`cli_test.go:~70-97`). Folding it into `TestParseTimingOptions` would mix two functions with different signatures, so I raise nothing.
- **No assertion on static prose.** The help text and the markdown rendering have no layout or wording test, which is correct for output only a human reads.
- **`TestComputeDigest` is not tautological.** Its expected values come from fixture literals: `alphaRun` is `{State: "halted", Row: "Darn-Write"}` and the `Other` counts are literals. The `shown` helper copies fields from the fixture event and calls none of the code under test (`digest_test.go:261-263`).

**Findings:** none.

**Tool calls:** none made. Every file I needed was already in my context.

**Throwaway repositories created:** none.
