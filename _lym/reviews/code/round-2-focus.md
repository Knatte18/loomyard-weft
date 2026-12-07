---
round: 2
focus:
  - "Shared pseudo-terminal opener under internal/testkit/ptykit (commits b8ac4db56, 952ef9a2d): do internal/claudecli/operator_test.go and internal/reedengine/attachgeometry_integration_test.go#startInPTY both use it with no second copy of the open steps, and do its cleanups suit startInPTY's teardown of the master and the process, error paths included?"
  - "Platform split of the kit and of the terminal step in internal/claudecli/operator_test.go: does every platform's build keep compiling with the package doc present, and does the test run the terminal step on Linux and call no skip elsewhere?"
---
