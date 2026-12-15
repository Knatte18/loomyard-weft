```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F14 fix, which the fixer applied as proposed. The fix adds two Edit targets and an empty-peer rule to card 7.

**Finding 1 — MEDIUM — card 7, Queue report paragraph and the `TestScheduler` row (new `answerLog.askAs`)**
- The new `TestScheduler` row has `scheduler.report` for peer A show one free slot and no holder of B while B holds one slot. That only works if `askAs` names the scheduler caller under `<peer>/…`.
- The card never says how `askAs` builds the caller key. The existing `ask` hard-codes `"hub"` (`scheduler_test.go:57`: `s.request("hub", …`).
- If `askAs` reuses `"hub"`, peer A's own holders carry no `A/` prefix. `scheduler.report("A")` then hides A's holders and subtracts them as another peer's, so the row asserts the wrong thing or fails.
- The fix's empty-peer rule covers the old callers, but the one new caller of a non-empty peer is left unspecified.
- Change needed: state that `askAs` names the caller `<share's peer>/hub`, so that it matches the `<peer>/` filter.

**Finding 2 — LOW — card 7, the empty-peer rule**
- The card defines the filter as "callers whose key starts with `<peer>/`". With an empty peer that prefix is `/`, which matches nothing.
- The fix adds "empty peer returns everything" as a special case. The text is consistent, but the rule is now two branches, and nothing in the card says the unfiltered branch applies to `Hold` too. The existing assertions on `.Hold` at `scheduler_test.go:139`, `146`, `236`, `243`, `260` and at `update_test.go:339` depend on it.
- A one-clause note that `Hold` is reported whatever the peer would remove the ambiguity.

I found nothing wrong with the two added Edit targets. `update_test.go:339` and `runsession_integration_linux_test.go:130` are the only `.report()` callers the card had not listed. The grep of `.report()` calls also shows `connection.go:109`, which card 7 replaces with `queueReport`.

Tool calls:
1. grep of `scheduler_test.go` for `ask` and the caller key, to see how the existing helper names its caller. My context did not hold the file's contents.

No throwaway repositories created.
