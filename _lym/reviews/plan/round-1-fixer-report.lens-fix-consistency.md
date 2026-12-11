```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix's change set for agreement with sibling cards, the overview and the code, as my context holds them.

**MEDIUM — the push-failure classes in cards 5 and 2 do not match `outcomeClassOf`.**
- Changed text: card 5 step 6 ("`outcomeClassOf` reads `gitrepo.ErrLeaseRejected` as `OutcomeRejected` … and any other push error as `OutcomeFailed`"). Card 2's rule bullet ("lease rejection (class `OutcomeRejected`) … other failure (class `OutcomeFailed`)") repeats it.
- Evidence: `internal/fabricengine/executor.go:180-208` maps other errors to `OutcomeAuthRefused`, `OutcomeProtected`, `OutcomeProtectedUnrejected`, `OutcomeRetriesExhausted` and others.
- Evidence: a plain `gitrepo.ErrPushRejected` already maps to `OutcomeRejected` (line 199-200).
- Result: as worded, a non-lease rejection would verdict as `lease refused`, and an auth refusal would not be `OutcomeFailed`. The twin rows `ARejectedLeasedPushIsLeaseRefused` and `AnyOtherFailedPushIsRefused` would then pin a mapping the engine does not produce.
- Fix: have the runner tell the lease error apart, for example with a dedicated class or a flag on the produced outcome. Have the rule read every class other than done and that lease class as refused.

**LOW — Shared Decision 38 in `00-overview.md` is now partly stale.**
- The text says a failed rebuild check and a non-lease refusal "end in an error naming a way forward, since the hourly retry meets them again until the operator acts".
- Card 5 and card 2 now give the baseline-skew case a way forward that needs no action and clears once the cutoff moves. The overview sentence still says the operator must act.
- Fix: add "except the baseline skew, which clears on its own" or similar.

Other siblings I checked agree with the fix: the card 2 and card 5 step order, the facts and field names, the test-row names, the cap and mutating-result rows, and the cards 8 and 9 cross-references.

Tool calls: none; my context already held every file I needed. I created no throwaway repositories.
