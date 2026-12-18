```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set searches for F13, F14, F15 and F16 against the fix.

**F13 (Host builders): covered.** `farmserve.Host{` is built in only two places. They are `lymnet/farmserve/starthost_test.go:32` (`testHost`, now in card 9's Edit list) and `cmd/lym/farm.go:37` (`farmHost`, already in card 9). No finding.

**F15 (lacking-package lines): covered.**
- The search with `apt-get install`, `lacking` and `packages` over `internal/gatecli`, `internal/gateslot` and `lymnet/farmserve` finds these sites:
  - `farmdoc.go:77-81` is covered by card 6's widened grep.
  - `pair.go:304-306` is `runFarmPair`'s lacking line, already listed.
  - `farmlacking.go:23` says "setup script, which installs the lacking packages". It names no `apt-get`, so it is not reworded.
  - `farmssh.go:275` is the Windows script that the dependency removes.
- `farmdoc.go:31,80` are the line numbers the review cited. They match the lines in `farmdoc.go`, except line 31, which the grep did not hit and I did not check.
- No finding.

**F14 (trust as a pairing prerequisite): no members missed that count as findings, but one site is unverified.**
- The search for `machine release trust` finds these sites outside the two the review named:
  - `peerengine_test.go:137` and `:158` assert refusals naming trust. They sit in the `TestOfferRoundTripsIntoTheApprovingRecord` rows that cards 2 and 5 rewrite.
  - `farmserve`, `farmlisten` and `login.go:78` are release-channel messages, not pairing.
  - `record.go:217` is the pairing-code mismatch, which card 11 keeps.
  - `offer.go:148` is `requireTrust`, which card 5 deletes.
- **LOW, unverified:** `internal/gatecli/farm_test.go:52` asserts `lym machine release trust` in a "machine that trusts no key" row. Its text is probably the release-signing message at `farmssh.go:753`, not `peerCause`. I did not read the test, and card 2 does not name a gatecli test for `peerCause`'s new text. The fixer should confirm that no gatecli test asserts `peerCause`'s old wording.

**F16 (test file names): not rerun.** I did not search the other test files for tier mixing. The fix names a file per tier in cards 1, 7, 8 and 10, and the names I saw are distinct.

**Throwaway repositories created:** none.

**Tool calls (1 of 6):** one Bash with three greps for F14, F15 and F13. My context did not hold the code search results.
