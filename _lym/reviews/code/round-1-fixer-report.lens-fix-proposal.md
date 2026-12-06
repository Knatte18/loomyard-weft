Three more places still say "once", and the fix did not touch them.

- LOW — `internal/gatecli/pair.go:282` prints "Run %s once on the farm machine." The long help now says to run it again after a reboot. `pair_integration_linux_test.go:555` pins the string, so the test changes with it.
- LOW — `internal/lymdirs/dirs.go:290` and `internal/gatecli/farmdoc.go:28` say "runs it once" and "runs that script once".
- NIT — `docs/gate-farm.md:77` says "run once on the farm machine".
- NIT — `pair.go` line 87 names a reboot and line 90 repeats the reboot case. They overlap but do not contradict.

F2's added `summary.md` sentence and F3's comment replacement hold. No counter-case found for either.

Tool calls:
1. Bash grep for "once" wording across Go and md files outside `_lym` and `.lym`: context did not show the other "once" sites or the test that pins one.

No throwaway repositories created.
