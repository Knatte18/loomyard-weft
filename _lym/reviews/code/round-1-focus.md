---
round: 1
focus:
  - "internal/hubview/run_test.go, the two restart tests (DevServeKeepsItsOwnPortAndTheDevMarks and the identity-keeping restart): does the hold cover every interval in which another process could take a port the test asserts on, including the span between picking a free port, closing it and the first server binding it?"
  - "internal/hubview/run_test.go, the restart tests with the injected Listen: do they still prove what they proved about the restart, namely that the next server asks for the recorded port and would be seen to fail if it asked for another or if the earlier server never closed its listener? Compare with how real net.Listen behaves at each step."
  - "internal/hubview/run_test.go, heldPorts and heldListener: trace Close, Accept and reuse of the shared TCPListener across two servers, including concurrency between the server goroutines, the deadline reset, connections left queued on a bound port between servers, and cleanup order against the servers' shutdown. Check that the comments on these declarations match what the code does."
  - "internal/hubview/run.go, Options.Listen and listenLoopback: does every listener the server opens go through the seam, is the *net.TCPAddr requirement stated and honored, and is production behavior unchanged when the field is nil?"
  - "Commit 46e22be33: do the message and its Root-Cause line agree with the diff and with the failure the decision record describes?"
---

Seed focus only; no verdict is implied.
