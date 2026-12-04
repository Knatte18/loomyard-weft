---
round: 2
focus:
  - "The apt-get recordings directory, `internal/farmserve/testdata/apt-get`: check against PATTERN-code-conventions how `internal/testkit/farmkit` (`apt.go` and the package's docs) and `internal/farmserve/apt_integration_linux_test.go` (`recordedAnswer` and the other readers of the recordings) name it, and whether every reader resolves the same directory from its own working directory."
  - "The `farmkit` apt-get stand-in and its callers, the farmserve tests and the root-mode farm test: check that any change to how the recordings directory is exposed leaves each caller compiling under its build tags, leaves no unused declaration or stale comment, and keeps functions that only tests call out of production files."
---

Both entries cover the sites where one path is shared between a test kit and the package that holds the recordings.
