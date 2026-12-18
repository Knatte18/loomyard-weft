```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F17–F24), looking for a concrete case where a proposal is wrong or breaks something else in the plan.

**MEDIUM** — F23, card 10: `-test-recheck` at two seconds does not keep a kick clear of the one-second floor.
- The changed text is: "with `-test-recheck` at two seconds so a kick beside a recheck stays clear of the one-second floor between link frames".
- Card 10 says a side sends one fresh offer and link frame "per recheck or `Kick`". It ends a link whose peer sends them "more often than once a second".
- The two-second figure only spaces rechecks from each other. A `Kick` fires on every record change (card 9), and the test's `Approve` or `Revoke` calls cause those. A kick landing less than a second after a recheck puts two frames from one side inside the floor, and the receiver ends the link.
- The test would then flake. The sentence's claim holds only for rechecks, not for a kick beside a recheck.
- A fix is to make the floor count frames sent by kicks as well, for example by coalescing a kick that arrives under a second after a send into the next send. The test could instead fire its kick away from a recheck.

**No other findings.** I built a counter-case for each of these, and none broke:
- **F17 (card 6):** `approve --offer <token> --hubs <every origin> --slots <n>` works on an already-approved peer, since `checkOffer` and `Approve` take a token for an existing peer. The `--hubs`-replaces-hubs warning matches `Approve`, which passes `origins` to `pinHubs` as the whole list.
- **F18 (cards 5 and 11):** a plain yes leaves out a declined hub whose packages are unchanged. It takes one whose packages changed, but the confirm text shows its packages, so that is shown and not silent.
- **F19:** card 8's meeting row for a hub left out with `--hubs` still covers the `needsApproval` behaviour that card 5's test no longer asserts.
- **F20:** the moved assertion lands in card 11, which runs after card 5, so the ordering holds.
- **F21 (card 8):** `needsApproval` now also returns true when this machine trusts no key and the offer names one. An operator who declines to pin sees a pending offer again at each exchange, the same as any unanswered offer. Card 11's routing already sends a pending offer to `approvePending`, which shows the key.
- **F22:** the key check holds in both cases. When the sender signs its own releases, its `lymrelease.Trusted` key is its own public key, and the receiver that pinned it reports that same string. When the sender relays under a pinned key, it matches a receiver that pinned the same one.
- **F24:** a loopback-only restriction on the flags leaves the tier1 test's `127.0.0.x` addresses unaffected.

Calls made: none. My context already held every changed file, so I read nothing further and created no throwaway repository.
