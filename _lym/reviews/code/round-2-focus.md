---
round: 2
focus:
  - "CPU priority across cgroups: the board entry asks that interactive programs win the CPU over a gate run, and names a systemd scope with a low CPUWeight as an option. Settle whether the mechanism in the diff (internal/gatecli/child_unix.go, internal/gatecli/child.go, internal/proc/memorycap_linux.go) delivers that against processes in sibling cgroups, on the memory-capped start path, the uncapped path and the fallback where no scope can be started."
  - "Scope start paths: where a gate process is started in a systemd scope, settle whether its exit status, signal delivery, process group, run records and teardown stay correct, including a start with a CPU property and no memory property."
  - "Which processes of a gate run get the lowered priority: check the tier shells, the build step (internal/gatecli/build.go), the prebuild's go build of ./cmd/lym (internal/gatecli/prebuild.go) and the go list in expandPackages (internal/gatecli/green.go)."
  - "Whether the priority and core-limit tests can fail: for internal/gatecli/tierrun_spawn_test.go and any other test of these properties, settle whether it fails when the behaviour is removed while the test binary itself runs under lym gate test with inherited priority and core limit, and whether it can read a value before that value is set."
  - "Coverage of the build step and Windows: settle whether a test fails when the build step stops starting its shell with the lowered priority and zero core limit, and whether the Windows priority class is tested or its absence is justified by where gates run."
  - "Claims about the effect: check the doc comments in internal/gatecli (child_unix.go, child_windows.go, doc.go) and _lym/landing/summary.md against what the code does for CPU priority, core dumps and what the tests observe."
---
