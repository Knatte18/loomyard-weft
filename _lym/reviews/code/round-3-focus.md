---
round: 3
focus:
  - "Where the diff adds tests that answer GitHub (internal/hubissues/hubissues_test.go's trustServer, internal/boardcli's fakeInbox with its /user and author logins), settle whether each answers recordings held by a contract test, or whether the decision record's added entries now rule on the gap."
  - "In internal/boardcli/serveopen.go, serveOptions clears the strand name but keeps the IntakeListing reader that boardcli's PersistentPreRunE sets for an intake strand; settle whether a board server spawned from an intake strand then refuses writes or loses or alters data."
---

The first entry restates the one open question about stand-ins for GitHub.
The second asks for a check of the board server's inheritance of the intake listing reader.
