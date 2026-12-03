# Farm: a busy update probe waits for its binary; settable test waits

The farmserve test `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts` failed now and then under load,
and the gatecli farm flows waited out production waits inside the farm listener and server subprocesses.
This change fixes the cause of the first and lets the flows shorten the second.

## What changed

- **A busy update probe is started again until its binary is free** (`internal/farmserve/update.go`).
  An update's probe whose start is refused because the received binary is open for writing
  is now started again until it starts or the probe's two-minute bound ends.
  The waits between starts run from 100 ms, doubling to a one-second ceiling.
  It used to give up after five starts, about 1.5 s of waits in all.
  A child forked while the binary was written holds the file open until it execs, which a loaded machine delays.
  Once the five starts ran out, the update was refused for good on a cause that says nothing about the binary.
  That is the likely cause of the failure the test showed under load:
  the update ends at the probe, so the test's wait for the refusal to lift never comes.
  The test now holds the binary open through five refused starts and checks the waits between them,
  so it fails where the starts are bounded by count.
- **`lymfarm serve -test-backoff <duration>`** replaces the dial loop's backoff, its first wait and its ceiling alike
  (`cmd/lymfarm/main.go`).
  Without the flag the backoff stays `farmserve.DefaultBackoff()`, one second doubling to thirty.
  A positive duration below one second is raised to one second, with a warning on standard error.
- **`farmlisten.Options.DrainWait`** replaces the listener's drain wait: its one-second first period and its eight-second ceiling.
  `lym gate farm listen` sets it from `LYM_FARM_TEST_WAIT` (`farmlisten.TestWaitEnv`), a Go duration.
  The same value replaces `lym gate farm pair`'s wait for a replaced listener's drain, also one second doubling to eight.
  Unset, both keep their production waits; a value that is not a positive duration is warned about and ignored.
  A positive value below one second is warned about and raised to one second,
  and a changed drain file still brings no read within a second of the previous one.
- **The gatecli farm flows run with fixed one-second waits.**
  Every `lym` call they make carries the environment value, so the listener a call or a pair starts inherits it,
  and every farm server they start carries the flag.

## Design decisions

- The listener takes its wait from the environment, not a flag, because the flows never start it themselves:
  `lym gate test` and `lym gate farm pair` start it detached, and it inherits their environment.
  The farm server takes a flag, beside its other `-test-` flags, since the tests build its command line.
- A test wait has a floor of one second, since these waits have no bound and such a wait wakes at most once a second.
  So a test wait removes the backing off, not the one-second period.
- The probe's retry is bounded by the probe's own bound rather than a count of starts,
  because the refusal ends when the last writer lets go, at a time no count predicts.
  The one-second ceiling keeps the retry within one wake a second.
- The redial floor, the connection heartbeat and the silence bound stay as they are:
  the flows wait out none of them on a passing run.

## Measurements

Each run was `lym gate test --host local --tier 1 --no-carry ./internal/gatecli -- -count=1` on one machine.
The figure is the package time on go's `ok` line;
the load average is the one-minute figure read before and after each call.

| Side | Run | Package time | Load before | Load after |
|---|---|---|---|---|
| Before, `8f162500a` | 1 | 129.7 s | 27.0 | 33.2 |
| Before | 2 | 98.7 s | 33.8 | 44.0 |
| Before | 3 | 97.2 s | 42.9 | 34.6 |
| After, `c669a0088` | 1 | 64.8 s | 9.1 | 11.4 |
| After | 2 | 72.1 s | 11.2 | 18.7 |
| After | 3 | 99.1 s | 18.7 | 32.3 |

The median fell from 98.7 s to 72.1 s.
The after runs ran at a lower load than the before runs,
and their own times rose run by run as their load rose.
The single farm flows' times also swing between runs of one side,
since the flows wait for one another under the limit of three farm rigs at once and share the binaries' builds.
So the medians do not isolate what the shorter waits save.
Every run, before and after, passed.
The after runs were taken at `c669a0088`; the one commit after it, `09710e5e2`, changes only comments and doc text.

The package's `gate.package_budget_exempt` row of 150 s is a config setting and is not changed here.
All six runs fit within it; the after runs' longest is 99.1 s.
Lowering the row to match the new times is left to be done after this lands.

## Merge danger

**Door:** two-way
**Blast radius:** farm
