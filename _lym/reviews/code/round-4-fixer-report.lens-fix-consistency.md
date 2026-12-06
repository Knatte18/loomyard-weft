```yaml
lens: fix-consistency
outcome: reported
```

Findings (lens fix-consistency):

1. **LOW**: `selfreading_contract_test.go` file header and the `TestUsageEndpoint_Contract` doc comment.
   - The header says the test "needs a registered account whose login holds an unexpired access token". The doc says it "pins that each window of the live answer holds the fields lym reads".
   - Neither mentions the new credentials-shape check, which now runs before the token search and can fail the test with `t.Errorf` or skip it on its own.
   - The skip condition also changed: a machine with no credentials file at all now skips earlier, with a different message.
   - Evidence: the new loop at the top of `TestUsageEndpoint_Contract`. The header at lines 1-3 and the doc at lines 47-50 were left as they were.

2. **MEDIUM**: the `expiresAt` check in the new loop disagrees with `accountAccessToken`.
   - `accountAccessToken` (`selfreading.go:131`) states "A login that records no expiry gives its token unchecked", and its code handles `ExpiresAt == 0` as valid.
   - The new check calls `json.Unmarshal(credentials.OAuth["expiresAt"], &expiresAt)`. For an absent key the map yields a nil `RawMessage`, which fails with an unexpected-end-of-input error. So the contract test reports `t.Errorf` ("expiresAt is not an integer") for a real login the reader accepts.
   - The review's `fix` said to error when `expiresAt` "does not decode into an int64", so this follows the proposal. It still leaves the new check disagreeing with the reader's documented tolerance, and the reviewer did not read that clause.
   - Fix options: tolerate an absent key (`_, ok := credentials.OAuth["expiresAt"]`) and fail only when it is present and not an integer, or drop the "no expiry" clause from `accountAccessToken` if that case cannot occur.

3. **No finding**: the summary edit.
   - `grep` for `both-windows` finds no remaining reference outside `_lym/reviews`.
   - The new Recordings bullet text matches the review's replacement and passed `validate-description`.

4. **No finding**: the `loginWithToken` doc sentence.
   - The sentence is consistent with the file it writes: `claudeAiOauth.accessToken` and an integer `expiresAt` are both present.

Throwaway repositories created: none.

Tool calls:
- 1 `grep` for `both-windows` across the worktree, excluding `.git`, `.lym` and `_lym/reviews`. My context held no search of the whole tree for stale references.
