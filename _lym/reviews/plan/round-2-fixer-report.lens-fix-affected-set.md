```yaml
lens: fix-affected-set
outcome: reported
```

Task: check the sets behind the set-premised findings F17, F18, F21, F22, F23 and F24 after the fix.

Findings: none.

- **F21 (`needsApproval` callers):** the grep shows the signature in card 8's Create list (`:15`), the Intent (`:81`, `:83`) and card 10 `:71`. Only `:15` carries the signature, and it has the new `trustsNoKey` parameter. Card 10's fresh-offer path calls `needsApproval` without naming arguments, so nothing there is stale.
- **F22, F23, F24 (`PeerLink` and test flags):** no card other than 10 mentions `PeerLink`, `-test-listen`, `-test-peer` or `peerServiceTestFlags`. Card 10's own sites are all updated: the Create signature, the PeerLink field list at `:63`/`:64`, the farmwire line, the flag paragraph and the tier1 test line.
- **F17 (card 6 way forward):** the plan's other mentions of `lym peer approve <machine>` do not word a package-added way forward.
  - Card 12 `:51` sits with the token-flow branch at `:49`, and the grep shows no package-added wording there.
  - Cards 2, 4 and 8 `:70` already name the token flow beside the verb.
  - Card 13 `:24` is docs prose, which I did not open.
- **F18 (`Declined`):** every site that consumes `Declined` is updated. Card 5 `:64` and `:66` cover recording it, `:79` has the new row, card 8 `:83` has the answered-hub rule, and card 11 `:44` filters on it.

Not checked: card 12 `:51` in full (whether its `approvals` line needs `--hubs`), and card 13 `:24` for the way-forward wording.

Calls made (one): a combined grep over the plan cards for `needsApproval`, `PeerLink`/test-flag names, `peer approve` forms and `Declined`, to find sites outside the cards the fixer edited.

No throwaway repository was created.
