# Gate fix reply

## Fixed

- `TestResume/an_adopt_hold_that_lands_after_a_hub-wide_resume_starts_keeps_the_bolt-hold_entry_its_adopt_wrote` (`internal/tenderengine/resume_test.go`).
  The test set up an extra pair, p1, that had no entry of its own.
  The hub lift uncovered p1, so the lift pushed it, as a hub resume always does for an uncovered pair.
  That push was correct, but it broke the test's "no pair pushed" assertion.
  The product code was right: p2, the pair whose bolt-hold entry the adopt wrote, was kept and not pushed.
  The fix drops p1 from the test env and leaves the assertion as it was.
  With p2 as the only pair, "no pair pushed" now checks the intended behavior: the held pair is neither lifted nor pushed.
  Commit `edb37895d`.

`lym gate test --gate darn-write` now passes: tier1 185/185 and tier0 185/185.

## Left

None.
