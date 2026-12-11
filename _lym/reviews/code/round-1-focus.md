---
round: 1
focus:
  - "internal/creelengine/identity.go and server.go: does the daemon compare each post's claimed sender against the peer read via SO_PEERCRED and pidfd and the strand identity record, and refuse a mismatch on every post path, with no path that skips the check?"
  - "internal/creelengine/identity.go: how are pid reuse, a peer that exits between the credential read and the identity lookup, and an unknown or missing identity record handled? Does each fail closed?"
  - "internal/creelengine/tenting_test.go and internal/creelcli/tenting_test.go: does a test post from a tented session under another strand's name and expect the refusal, as the goal states? Did any existing assertion get loosened or rewritten to pass?"
  - "internal/creelcli/tenting.go: what does this new code add, and is it within the goal's scope (daemon-side check) or does it widen it?"
  - "doc.go files in creelcli and creelengine: do the doc changes match what the code now does, and do they follow the repository's comment conventions?"
  - "Commit messages against the diff: does each describe what actually changed, and is any departure from the goal recorded?"
---

Round 1 seed. The decision record holds only the Goal, so scope is judged against that text.
