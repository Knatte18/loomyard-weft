---
round: 2
focus:
  - "The stored recordings session-ends.json, session-not-started.json, session-paste.json and session-start-stop.json under internal/testkit/tmuxrec/testdata/: settle whether each is the recorder's own output as pattern/PATTERN-test-stand-ins.md requires, with a source block naming the run that produced it and no hand-written content, and whether every test replaying them still checks what its name and doc comment state, with no assertion widened or removed."
  - "internal/testkit/tmuxrec (session.go#PlayOutside, the Replay type in tmuxrec.go and their tests): settle whether a replay that no call reached, and a call the recording cannot answer, each fail the calling test, whether a test pins each of the two failures, and whether any existing PlayOutside caller can now fail or pass for the wrong reason."
  - "The change description at _lym/landing/summary.md: settle whether its claims about the stored recordings, including any claim that they were not recorded again, and about what PlayOutside fails on match the diff at HEAD."
---

Each entry covers text that no fresh reviewer has seen once the fixes are in.
