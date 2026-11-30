```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced everything the diff's changes reach outside the lines it touches, and the diff leaves no member of that set wrong.

**Per change, the set found:**

- **`afterRun` signature** (new `runStart uint64` parameter, `tmuxkit.go:168`). Callers: `Main` at `tmuxkit.go:142` and `:154`, `tmuxkit_unix_test.go:185`, `tmuxkit_test.go:109`, and `tmuxkit_integration_linux_test.go:123` and `:190`. Covered: every caller is updated. The existing tests pass `0`, which keeps their earlier behaviour, because no start time is below 0.
- **`leftovers(dir, runStart)` signature** (`tmuxkit.go:248`). Its one caller is `afterRun` at `tmuxkit.go:180`. Covered.
- **New `procStartTicks`** (`proc.go:89`). Callers: `Main` at `tmuxkit.go:137`, `leftovers` at `tmuxkit.go:260` and the test at `tmuxkit_integration_linux_test.go:184`. It is unexported, so it is not added to the export lists in the package doc (`tmuxkit.go:63`) or `PATTERN-test-isolation.md:102`. That is correct. Production code reaches it through `Main`, so `PATTERN-test-only-code` holds.
- **Stderr output: the new machine-finding line, and the "left running by the package" line now limited to this run's processes** (`tmuxkit.go:189`, `:192`).
  - The only reader outside the package is `internal/websterengine/verifygate_test.go:197-199`. It reads the log of a failing package as opaque text, using its own literal `tmuxkit: a stray entry`, and parses neither line, so it is not affected.
  - No doc or stencil quotes either message.
  - The new line uses the same `tmuxkit: machine finding, this package is not failed for it:` opening as the lines in `gitentry.go:165-175`. Covered.
- **Behaviour: a process started before the test binary is killed and reported, not failed.** Rule documents describing the leftover scan:
  - The package doc at `tmuxkit.go:31-36` is updated.
  - The `afterRun` doc at `tmuxkit.go:157-167` is updated.
  - `pattern/PATTERN-test-isolation.md:93-101` is updated.
  - The `PATTERN.md` index line for `PATTERN-test-isolation` does not describe the leftover scan, so it needs no change.
  - Other text about the leftover scan stays true and needs no change: the binary-killed bounds at `tmuxkit.go:70` and `PATTERN-test-isolation.md:87-88` and `:133`, and the watchdog statements at `tmuxkit.go:57` and `PATTERN-test-isolation.md:97`.
  - No other `pattern/` file or document under `docs/` describes the scan. I grepped for "leftover", "left running" and "watchdog daemon".
- **Grace wait now waits only on this run's processes.** It is described at `tmuxkit.go:165`. `leftoverGrace` (`tmuxkit.go:111`) and the "up to two seconds" at `PATTERN-test-isolation.md:95` describe the wait without naming whose processes it waits on, and both stay true.

**Rubric checks:**

- **Declared PATTERN changes landed:** my directive declares none, so there is nothing to check.
- **Commit messages and departures** (`git log` over the range): neither commit has a `Pattern-Departure:` trailer, so nothing needs judging. `2b66f2933` has a `Root-Cause:` trailer. Whether that trailer is right belongs to the handler and the correctness lens.
- **Stencil wording:** the diff changes no stencil.
- **The repository's own rules:**
  - `PATTERN-test-isolation`: the doc for the behaviour change lands in the same diff.
  - `PATTERN-test-speed`: the new test calls `tiergate.Require(t, 2)` and `t.Parallel()`.
  - `PATTERN-child-processes`: the kill goes through `proc.KillPID`, as before.
  - No violation found.

**Findings:** none.

Tool calls:
1. Grep for the callers of `afterRun`, `leftovers` and `procStartTicks`, for readers of the `tmuxkit:` lines, and for the message text outside tmuxkit. My context held only the diff's own call sites and a list of files.
2. Grep of `pattern/`, `PATTERN.md` and `docs/` for text describing the leftover scan. My context held only `PATTERN-test-isolation.md`.
