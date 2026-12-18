# Rerun locally more tests a farm run skips for missing host capabilities

A tier run that passes on a farm peer already reruns on the local machine the tests that skipped there
for a missing program or host capability, and the call fails when one of them fails there.
The rerun is narrowed to those tests' packages and selects them by name;
a tier that cannot select tests by name, or whose command takes no targets or no `{args}`, reruns whole instead.
The upkeep checks placed on the farm are the exception: their skipped tests stay skipped, named in the call's output.
A call that ran on this machine reruns nothing.

The tests are picked by the last line each one prints when it skips,
read by `missingToolSkip` and `missingCapabilitySkip` in `internal/gatecli/counters.go`.
`missingCapabilitySkip` missed several reasons that depend on the host, so a test giving one on a peer was not rerun.
It now also matches these:

- no systemd user manager to cap a scope's memory, no uv-managed CPython, and a host name that does not resolve;
- a refused unprivileged network or PID namespace, no cpu controller for a scope,
  and no `memory.events` or cgroup v2 path for a process;
- a kernel that does not list a process's children in `/proc`, and a host with no dpkg status;
- `dev.tty.legacy_tiocsti` being on, and a git that is too old or cannot create a reftable repository;
- an npm local cache that lacks what a test installs, and a missing `cargo-nextest`.

Some tests printed command output after the reason, so the pattern would have read the wrong line.
Those skip sites now log the output first and end on the reason.

## Design decisions

- The study `docs/research/finalize-webster-gate-time.md` says nothing runs the skipped tests before a landing.
  The run logs show otherwise: the local rerun has existed since `201c69ff8`
  and took 20 tests in the finalize call named under Cost.
  This change widens that rerun instead of building a second mechanism.
  The study's preamble now says that a passing farm call already ran most of the skipped tests locally,
  and its index entry records the coverage gap as closed.
- The pattern names each reason phrase, not a broader one such as `on this machine`.
  A broad phrase would also catch skips that happen on every machine,
  such as `no registered account on this machine holds an unexpired OAuth access token`.
  Those tests would be rerun locally for nothing.
  The table test in `counters_test.go` holds that reason as a row that must not match.
- `pytest is not installed for python3` stays unmatched: the local machine, Neve, skips that test too.
- A test that skips again on the local machine stays a skip of that machine, as before.

## Cost

These figures are a projection from call `1797452787313008557-815929`, a passing finalize call on Septim,
not a measurement of the change.
The added work is per finalize call placed on a farm peer that lacks these capabilities.
The projection is 19 more top-level tests in four packages in the local rerun.
Those 19 skipped on Septim, passed on Neve, and ran nowhere before the landing.
Two of the packages, `internal/proc` and `internal/reedengine`, were not in that call's rerun,
so two more test binaries are each built, vetted and run.
`internal/gatecli` and `lymnet/farmserve` were already in it.
`TestRun` in `lymnet/farmserve` is a table test, so selecting it by name reruns all its rows.

The projection counts only the memory-cap, CPython and name-resolution reasons.
What the other added reasons cost on a peer that gives them is not measured.

`lym gate report` gives that call 45,030 passed and 163 skipped across its two tiers.
The report folds the local rerun into the farm record, so no post-change reading can show the rerun separately.

## To check by hand

- The added cost under Cost is projected from one call's log, not read from `lym gate report`.
  Check that this is enough, given that the report cannot show the rerun on its own.
- The `dev.tty.legacy_tiocsti` skip path in `internal/testkit/lymbin/tenter_linux.go`
  has not run on a host with the setting on.
- `TestNextestJUnitContract` still skips on a machine with no `cargo` on PATH, so the rerun does not cover it there.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
