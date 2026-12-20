---
round: 2
focus:
  - "internal/viewcli/hubs_test.go, TestListHubs: does its expected no-prime text match what the hub panel now renders from PrimeOfHub in internal/hubgeom/primeofhub.go, and does tier 1 of internal/viewcli pass?"
  - "Every test and caller that depends on the text of PrimeOfHub's zero-prime or more-than-one-prime error, including packages outside internal/hubgeom such as viewcli, machinecli, peercli and hubfacts: does each still hold, and was each affected package's test run?"
  - "internal/hubgeom/primeofhub.go, PrimeOfHub: the answer key admits a child of the hub's own repository as the hub registry records it, or one with a weft sibling. Does the code, together with any ruling in the record's Rulings section, meet that bullet, including for a prime whose records sibling is missing?"
  - "internal/viewcli/hubs.go, refuseWithoutPrime, and the PrimeOfHub errors: does each path show one way forward that fits its cause, for both the zero-prime and the more-than-one case?"
  - "internal/hubgeom/primeofhub.go, the claimant loop: with a child that is a linked worktree of a repository outside the hub and has a records sibling, what does PrimeOfHub return or report, both alone and beside the real prime?"
---
