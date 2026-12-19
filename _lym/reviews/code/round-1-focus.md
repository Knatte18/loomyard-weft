---
round: 1
focus:
  - "Coverage across the whole diff: for each assertion removed or moved (including the deleted bootstrapheal, prepush_skip and pusher test files), settle whether a flow test still asserts the same behaviour, or the change description names why it is dropped."
  - "Dropped rows that commit messages say another package holds (headroom and gate rows in internal/pattern and internal/loomshed, the changed-files rows in internal/tierlint, the once-per-head mail row): settle whether the named tests really assert the loomcli-level behaviour that was removed."
  - "Merged flows sharing one fixture, pair or hub: settle whether each step's assertions can still fail for the reason they name, or whether state left by an earlier step now satisfies them vacuously (negative checks, unchanged-state checks, counts, order dependence, parallel subtests)."
  - "The two Loosened-Check trailers and any other weakened check: settle whether each is named and whether the stated covering assertion exists."
  - "Acceptance: settle whether the diff and change description support the record's target of at least halving the package's git calls per tier run as lym gate report gives them, and whether the record's aim of a few broad flow tests, as 42172d7c2 did for internal/fabricengine, is met."
  - "Comments, test names and fixture or template descriptions left by the merges and deletions: settle whether they still match what the tests now do and whether any names a removed test, template or helper."
---

Seed focus only. The decision record holds the aim, the reason and two done-when conditions, with no decisions or rulings.
