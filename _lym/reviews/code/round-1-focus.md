---
round: 1
focus:
  - "internal/landingshed/finalize_batch.go: does the extracted take, stand, gate-verdict and bisect logic keep the pre-change behavior on every path, including error returns, ordering and the member left out of a chain?"
  - "internal/landingshed/finalize_batch.go: do the new rule functions perform no reads, as the Idea asks, or does any still read state or call a helper that does?"
  - "internal/landingshed/finalize_batch_test.go: do the tier0 tables assert independent literal expectations, or compute them with the code under test?"
  - "internal/landingshed/finalize_batch_test.go: is there a test that runs a batch where one member is left out and the others still land, and does it live in loomcli's flow test as the Idea says?"
  - "internal/landingshed/finalize_batch_test.go: do the new tests overlap the existing `memberMayLand` table test or the flow test, or could narrow tables merge into one broad test?"
  - "Commits 114096180 and 2ca597469: does the diff stay within the board entry's scope (take and bisect rules), or does it also change the judge rule or other behavior it did not ask for?"
---

The decision record holds only the board entry under `## Goal`, so the entry is the measuring stick.
The diff touches two files, both in `internal/landingshed`.
