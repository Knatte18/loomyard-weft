---
round: 1
focus:
  - "lymnet/farmlisten/release.go keepRunning and keepFetched: trace every exit (success, lock not taken with nil error, kept serial already as new, verify or parts failure, local failure such as temp dir or disk, lost connection, hub shutdown, a farm that answers nothing) and settle for each what closing the connection leads to on the next Hello, including whether any path can fetch and reconnect repeatedly and whether fetchFailed is set, or left unset, correctly."
  - "lymnet/farmlisten/update.go report and deploy.go fetchToKeep: the farm is marked down and later disconnected while the fetch waits its turn and runs. Settle what this does to runs, leases and provisioning of that farm, and whether the skip conditions (unusable login, earlier failed fetch, existing kept release, running 0, failed or pending serials) match what the decision record asks for and what docs/gate-farm.md and doc.go say."
  - "lymnet/farmserve/offer.go offerRelease and sendRelease, with farmlisten signKeep and releaseFetch.sign and add: settle whether the caller gets the running release's signed manifest ahead of the chunks in every ordering, given the per-connection offered serial, offers sent from separate goroutines, a farm storing or starting another release meanwhile, and an offer consumed by signKeep that was not the answer to the fetch."
  - "Compatibility with a farm of an earlier build, per the decision record: check the base commit's farm side to settle how such a farm answers a fetch of a release it did not offer (parts alone, nothing, or something else), and whether the caller reaches the link push in each case."
  - "lymnet/farmlisten/release.go claimOffer, takeInTurn and nextOffer with the new keep kind: settle whether a waiting keep or offer can be lost, replaced or run against a stale or dropped farm, and whether h.fetch is read and cleared safely."
  - "Tests: settle whether lymnet/farmlisten/deploy_test.go and the added steps in internal/farmlive/update_integration_linux_test.go prove what they claim (in particular that the deploy after the keep goes over the login, and that the old-farm case matches a real old farm), which refusal paths of keepFetched and CheckParts go untested, and whether each changed test ran in its tier."
---

Seed for round 1. The entries are questions to settle, not verdicts.
The decision record's Goal is the only filled section of the answer key; there is no plan and no ruling.
