---
round: 2
focus:
  - "Check whether `planHoldWrite` in internal/boardengine/ownerplan.go is still present, and whether any production function is reachable only from tests; settle whether the board entry's remedy (remove it, or give it a first caller) is met."
  - "Check `WriteHold` in internal/boardengine/holdwrite.go after any inlining: its other-machine branch returns the standing hold without writing, a same Kind and Subjects hold skips the write, otherwise the hold is appended; settle whether a test still pins each branch."
  - "Check the `testOnlyCodeAllowed` list and doc comment in cmd/lym/testonlycode_linux_test.go: settle whether every entry still names a function that exists and only tests call, and whether the comment describes each kind of entry."
---
