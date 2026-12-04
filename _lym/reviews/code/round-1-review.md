---
verdict: APPROVED
---

The diff does what the board entry asks, and no lens or handler check found a defect.

- **Prelude.** `coreDumpsOffPrelude` (`internal/gaterun/child_unix.go:28`) now reads `ulimit -S -c 0; `.
  The code-correctness lens ran it under dash: a child reads `0 unlimited` under an unlimited hard limit, and `0 4` under a 2048-byte one.
  So the hard limit is kept.
  Bash in POSIX mode also prints `-c` in 512-byte blocks.
  No other place builds or matches the old prelude string.
  The other `ulimit -c 0` texts in the repository describe a shell command in general, never the gate's prelude, so they stay true.
- **`LimitCoreDumps` guard.** `internal/farmserve/sandbox_linux.go:21` sets `{1,1}`.
  With the hard limit above 0 that only lowers the hard limit, which needs no privilege.
  So every server and runner still ends at 1, soft and hard, and a piped core is still aborted.
  The `keepLowerHardLimit` EPERM fallback behaves as before under an outer hard limit of 0.
  The change description records this check, and the code bears it out.
- **Spawn test.** `wantHardCoreLimit` matches what `ulimit -H -c` prints, including the `unlimited` case and integer truncation.
  The shell inherits the test process's limits: with a `PATH`-only environment, `runScopedPlatform` starts it directly (`internal/proc/memorycap_linux.go:176-177`).
  The new assertion would fail under the old prelude (`0 0` against a non-zero hard limit), so it guards the defect the `Root-Cause:` trailer names.
  It is one assertion added to the existing broad test.
  The command-line check stays necessary, since an inherited soft limit of 0 hides the prelude's own effect, as the doc comment says.
- **Docs.** The `gaterun` and `gatecli` package paragraphs and the constant's comment match the prelude's behaviour.
- **Change description.** `two-way` holds: the diff changes no record format, config meaning or stored data, and pushes nothing.
  `gaterun` names the module whose shells the change alters.

## Rejected

- Stale `ulimit -c 0` wording at `cmd/lymfarm/main.go:7`, `internal/gatecli/farmdotnetrootmode_integration_linux_test.go:52`, `internal/farmserve/runner_integration_linux_test.go:308` and `internal/farmserve/ramroot_integration_linux_test.go:166`, which the scope lens passed on: each names such a shell as a general case and never claims the gate runs it, and each guard still covers a caller whose own hard limit is 0.
- The constant's comment says a root-mode farm server "raises its soft limit to 1", though `LimitCoreDumps` also lowers the hard limit to 1: the sentence is true as written and explains why the hard limit must stay, so it is no defect.
