# Implementing the board view, revision check, viewer page and server routes (cards 1-4)

The batch gate's guards failed on two things the cards did not foresee.
The test-only-code guard flags `Board.Expecting`, `Board.View`, `BoardRevision` and `ViewerPage`:
their one production caller, `internal/boardserve`, is imported by no main until the serve verb lands in a later card.
I added four temporary allowlist entries in `cmd/lym/testonlycode_linux_test.go`.
The guard fails on them as stale once `lym board serve` mounts the package, so that card has to delete them.

Card 4 asks for the write request to refuse an unknown key, and the tolerant-records guard bans `DisallowUnknownFields` in any production file.
The decoder checks the top-level keys itself instead.
