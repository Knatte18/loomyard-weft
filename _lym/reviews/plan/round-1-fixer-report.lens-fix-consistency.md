```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix's change set for agreement with sibling cards, shared decisions and cross-references (lens fix-consistency).

1. **MEDIUM.** `_lym/plan/07-hubview-action-runner.md`, `lifecycle.begin(key, note)`, the new busy 422 and `runAction`; `08-hubview-header-and-switches.md`, the `autonomy` key.
   - **What is wrong:** the new refusal is per hub, but `begin` receives only a key, so it cannot tell hubs apart.
   - **Evidence:** card 7 says `begin` "refuses with 422" "While an action of the same hub and key is in flight", yet the signature is `begin(key string, note func() string)`, and `runAction` takes it "with the item's key". Card 8 passes the bare key `autonomy` and promises the refusal "while a write of this hub still runs". Card 9 passes bare `farm` and `placement`. One server serves many hubs, so bare keys would let hub A's running write refuse hub B's. The flight map is stated as "keyed by the hub's shortname and the item's key", and `begin`'s key is not.

2. **LOW.** `08-hubview-header-and-switches.md`, `autonomySetter` now passes `hubview.ViewWhy`.
   - **What is wrong:** card 8's `**Uses:**` list does not name `plan:internal/hubview#ViewWhy`, which card 7 creates. The list does name card 7's other exports that card 8 uses (`startBuiltServer`, `postAction`, `seedHaltedRun`).

I made no tool calls.
