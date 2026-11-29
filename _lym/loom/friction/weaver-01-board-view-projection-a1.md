# Implementing card 1, the board view projection

The card split leaves the batch gate unable to pass on its own.
`Board.View` and `BoardRevision` have no caller in a main package until the server is wired in, so the test-only code guard fails.
The parent ruled that the guard stays red until then.

The card also writes `board-data.js` while leaving its replay claim to card 3, which failed two replay integration tests.
