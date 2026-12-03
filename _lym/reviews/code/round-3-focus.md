---
round: 3
focus:
  - "internal/landingshed/finalize_batch.go, judgeMember and the pure rule deciding whether a batch may land a member: does the split keep the earlier behaviour? Compare the precedence of leave-out causes (an ended, stopped or owned-elsewhere reconcile entry, or an unreachable report, leaves the member out before the parent-owner check), which seams are read under which conditions (OwnedElsewhere only when the push is not skipped, the pull-request inputs of resolveWithParentRule), and whether gathering facts before deciding changes the reason or error returned, or adds a read that can fail where the member was left out before it."
  - "The tier 0 test of that rule in internal/landingshed: does it call tiergate.Require(t, 0), hold a row for each leave-out cause and one that lands, take its expected values independently of the code, and catch a wrong precedence? Is TestFinalizeQueue_LeavesOutAMember in internal/loomcli still the batch flow test?"
  - "_lym/landing/summary.md: do its Design decisions and other claims about moving the batch member rule into a pure function match the diff?"
---
The entries cover the restructuring of the batch member rule, its test and the change description's account of it.
