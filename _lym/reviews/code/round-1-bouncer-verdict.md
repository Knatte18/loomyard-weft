---
verdict: CONTINUE
rationale: "F1 is BLOCKING: the review ran tier 1 of internal/viewcli and TestListHubs fails on this tree at internal/viewcli/hubs_test.go:173 because it still asserts the old no-prime error text"
---

Round 1 has four findings, and the BLOCKING one alone keeps the loop open. No finding was relabelled, and the review carries no `## Focus departures` section.

- F1 (BLOCKING, design): gating. The diff breaks `TestListHubs`.
- F2 (MEDIUM, decision): not gating by class, but open. The review leaves it to the run's parent whether the records-sibling test alone meets the first Wanted bullet, or whether the hub-registry route must also be built. A ruling on the record or an implementation settles it.
- F3 (LOW, consistency): the way forward in `refuseWithoutPrime` is stale and doubled.
- F4 (LOW, design): `PrimeOfHub` collects prime names rather than the claiming children.
