```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims lens, checking the factual claims in the new cards 25–29 against HEAD.

no findings

What I checked and found to hold:
- The line counts (16413, 7085, 7681, 10012) and the sum 63520, the margin of 3621 and the Before total of 59900.
- The builder-cap check passes any count below the cap.
- `7fb00112a` adds to `TestPush`, `TestOwnBranchPlumbing` and `TestPush_AFailedRecordAfterALandedTransferStillSucceeds`. The three bindings are in `push_test.go`.
- The tests behind the "Known places" pattern entries belong to the packages the cards put them in.
- No `internal/landingcore` test names the autorun or landing-record rules.

I created no throwaway repository.

Tool calls:
1. Grep and `ls` for the cited tests' packages and `landingcore`'s test files: my context had the pattern hits but not where each test is declared.
2. `git diff` of `7fb00112a` on `push_test.go` and `ownbranch_integration_test.go`: my context had only its stat.
3. `git diff` of `7fb00112a` on `push_destination_integration_test.go`, plus a grep for the bindings: neither was in my context.
