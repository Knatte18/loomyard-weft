# Name the parked tasks in the raddle filing notice

The notice the raddle filing sends to the parent always said "every filed task is released, bar one under a park",
whether or not any filed task stood under a park.
A reader could take it as a fact that something was parked and pass it on.

The notice now lists the filed tasks held back by a park, and says nothing about parks when there are none.

- A new `Parked` seam on `loomshed.RaddleFileDeps` returns, in order, the filed slugs that are draft and under a park on the board.
  `internal/loomcli/raddlewiring.go` implements it.
- A task counts only while it is still draft, so a park set on an already released task does not report it as held back.
  The test is draft status, not an empty release stamp: a task re-drafted after a release keeps its stamp but is held again.
- A failure to read the parks halts the row before the notice is sent, like a failure to send it.

## To check by hand

- `internal/battencli/wire_seams_test.go`: confirm the table of intentionally nil seams covers `RaddleFile.Parked`,
  which battencli leaves unset because it runs no raddle row.
- No test covers the board-backed `Parked` closure in `internal/loomcli/raddlewiring.go`, nor the halt when it returns an error.
  The added test checks the notice wording with a stubbed seam.

## Merge danger

**Door:** two-way
**Blast radius:** raddle
