# Writing the tmux-tier broker test for card 11

The card asks for `claude.keep_warm_cap` of a few seconds, but the claude config refuses a cap under 60 seconds.
The test therefore waits out five 60-second caps and takes about 310 seconds, far over tier2's 60-second package budget.
A `gate.package_budget_exempt` entry for `internal/creelcli` is a guard key only the parent can set.

The test also found two defects in earlier cards' production code, fixed in the card 11 commit:
the brokered start sent an empty engine, and the host runner set the pair's parent orch name as the spec's Parent.
Tenter's approval store lies under the password database's home, so the test writes one approval entry there per run, and skips where that directory is read-only or the kernel lacks Landlock ABI 9.
