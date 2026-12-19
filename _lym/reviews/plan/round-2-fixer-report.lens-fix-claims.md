```yaml
lens: fix-claims
outcome: reported
```

Task: check that the claims the fix added or rewrote hold against the code at HEAD.

**Findings**

1. **LOW.** Card 14, added window case: "a status at Land with `batten.close_window` on opens no window".
   - The case does not say that the status history holds an Open-Window entry.
   - Without that entry, `pastOpenWindow` answers false (`window.go:121-126`), and `reopenWindow` returns at `window.go:67` before it reaches `windowClosed`.
   - A case built that way passes even if `windowClosed` or `closesWindowAt` is broken, so it would not show that the method acts on the new function's answer.
   - The first clause of the bullet, "a status past Open-Window with no client attached", does not clearly carry over to this one. State both "history holds Open-Window" and "no client attached".

I found no other false claim:

- **`closesWindowAt`:** the row set and `window.go:133-139` match the code.
- **`pastOpenWindow`:** both rows give the answers the card states.
- **Member count:** card 13's "seven members" matches its Edit list.
- **`HubSlots`:** the counts of 1 and 0 follow from the `driver != geom.Slug` filter.
- **Card 17 examples:** the named types are declared and used in the flow files today. `deploy_integration_test.go` carries a build tag, but it declares none of these types and hides nothing in `rig_test.go` from the flows.

Tool calls:

- One grep of the flow test files for the named fake and recorder types, and of card 16 for the same names, because my context showed only per-file match counts and did not show card 16.
