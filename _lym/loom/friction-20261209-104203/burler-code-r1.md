# Burler code round 1 fix — friction

A red-check break in `internal/hostwait` (the limit check disabled) hung a `gitexec` test in another package.
That test's fake `Sleep` did not advance its clock, so `Wait` looped and logged until the kernel killed the gate run at the strand's memory cap.
A break in one package should be checked against the tests of its importers before a gate run; I ran the break set against every package at once.

The tier-0 purity guard bans `gitexec.Run` as a raw substring, which also hits `gitexec.RunGit` in a test that spawns no git, so those tests moved to tier 1 in a file of their own.
