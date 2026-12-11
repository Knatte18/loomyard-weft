---
round: 1
focus:
  - "internal/farmlisten/tentpeer_linux_test.go: does each test assert what the decision record's Option A asks (only a lease request opens a connection; unknown or config-like kinds and a wrong protocol are refused or closed), and would each fail if the listener accepted that request?"
  - "internal/farmlisten/socket_test.go: 31 lines were removed. Were they moved into the new file with the same assertions, or was coverage dropped or loosened?"
  - "Scope against the record: does the diff avoid building peer or command enforcement (SO_PEERCRED, listener-rendered commands)? Does it avoid claiming in tests or doc.go that the worktree check or the raw-command refusal is enforced today?"
  - "internal/farmlisten/tentpeer_other_test.go and testmain_test.go: are the build tags and the non-Linux stub consistent with the repository's conventions for platform-specific tests, and does the testmain change affect other tests in the package?"
  - "Test economy and flakiness in tentpeer_linux_test.go: how is the tent-like peer set up, and are there timeouts, sleeps, goroutine or socket leaks, or cleanup problems?"
  - "internal/farmlisten/doc.go and comment conventions: do the added lines match the repository's comment rules and describe the behaviour the tests pin?"
  - "Commit messages and the change description: do they say the board note for the peer-worktree and listener-rendered-command checks was filed, or leave it out? Is that consistent with the record?"
---

Seed focus for round 1, built from the decision record (Option A) and the diff stat. Nothing has been reviewed yet.
