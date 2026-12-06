# A tackler strand ends once its verdict is read

`tackler-strand-ends` · Task · bug, shed, shuttle, reed · running · Code-Burler-Review

## Seen (orch, 2026-12-06)

A tackler strand, `ly:tackler` in the prime's session, stayed open and idle after it had written its verdict
("resume to Worktree-Create") and ended its turn.
The run it settled had moved on; the pane stood until the orch removed it with `lym reed remove --name ly:tackler`.
A creel post to it woke it for a fresh turn, in which it only restated its verdict.

`internal/sheddriver/tackler.go`'s `concludeWait` stops the strand only on the failure paths
(`stopRunAndHandBack`: died, timeout, API error, no verdict).
On a finished run with a verdict, nothing ends the strand.

## Idea

Once the tackler's verdict is read, end and remove its strand, as the failure paths already stop it.
A test: a tackler call whose run finishes with a verdict leaves no live strand behind.
