```yaml
lens: code-tests
outcome: reported
```

I reviewed the diff's tests under the code-tests lens and found nothing to report.

**Per behaviour, the test that pins it, or none.** `TestCheck` compares the whole list of finding names with `slices.Equal` (`internal/raddleparser/check_test.go:200-203`). So each refusal row below pins exactly one `risk-settled-invalid` finding and nothing else.

| Behaviour | Pinning test |
|---|---|
| A record bullet listed in `settled_risks` is exempt from `risk-uncarried` (`check.go` `coverage`, `exempt`) | `TestCheck/SettledRiskPasses` |
| A risk whose task is gone from the board passes as landed | `TestCheck/SettledRiskOfATaskGoneFromTheBoardPasses` |
| A risk that is no Open risks bullet is refused, and `continue` stops any second finding | `TestCheck/SettledRiskThatIsNoRecordBullet`; "Risk nine" names no slug in backticks, so a missing `continue` would also add a landed-not-named finding and the exact compare would fail |
| A settled risk that a part also carries is refused | `TestCheck/SettledRiskCarriedByAPartToo` |
| An empty `landed` is refused | `TestCheck/SettledRiskWithNoLandedTask` |
| A `landed` slug the bullet does not set in backticks is refused | `TestCheck/SettledRiskListingATaskItDoesNotName` |
| A bullet naming a task still open on the board is refused (`openWork`) | `TestCheck/SettledRiskWhoseTaskIsOpen`; it adds `done-task` to `board_checked`, so `board-unchecked` stays out of the exact compare |
| `openWork` skips the run's own entry | none |
| `openWork` ignores entry kinds other than task or project (an open note) | none |
| `openWork` refuses an open project | none |
| A slug named twice in one bullet gives only one finding (`slices.Compact`) | none |
| `settled_risks` decodes from proposal JSON through `Parse` | none: no test decodes a proposal JSON that holds the key |
| Lens `coverage` and `code-tests` text | `TestConfigTemplate_DecodesAndIsSelfConsistent` (`internal/lenses/config_test.go:427-443`) pins the new sentences |
| Lens `test-gaps`, `guard-reach` and the language layers' `test-gaps` | none; this is static prose and exempt |
| Stencil and spec wording | none; this is static prose and exempt |

**Findings:** none.

Each "none" row above is a single branch, case or key. None of them broke before. None guards against wrong code landing, data loss or a corrupted record:
- If the `settled_risks` JSON tag were broken, the key would decode to nothing. `risk-uncarried` would then refuse the proposal loudly; the risk is never silently dropped. `Parse` (`internal/raddleparser/proposal.go:172-181`) uses plain `json.Unmarshal`.
- The exemptions in `openWork` only stop false refusals.

The rubric says a missing test for such a case is no finding.

One item is outside this lens, for the handler. The `code-tests` entry in `config_test.go` now pins two sentences where it pinned one. The added sentence, "A missing test for any other single case, branch, refusal or key is no finding.", is a new assertion on static prose, which is beyond the pinned-sentence update the board entry asks for. Weigh it under "Test economy".

No throwaway repository was created.

Tool calls:
1. grep of the `TestCheck` assertion loop and the fixture's `§` substitution. My context did not show how rows are compared (exact or subset), or that `§` becomes a backtick in the record.
2. grep of the proposal decoding in `proposal.go` and of tests that drive `Parse`. This settled whether a broken `settled_risks` JSON key fails loudly or silently.
