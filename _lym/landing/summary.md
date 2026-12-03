# Farm: a busy update probe waits for its binary; settable test waits

The farmserve test `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts` failed now and then under load,
and the gatecli farm flows waited out production waits inside the farm listener and server subprocesses.
This change fixes the cause of the first and lets the flows shorten the second.

## What changed

- **A busy update probe is started again until its binary is free** (`internal/farmserve/update.go`).
  An update's probe whose start is refused because the received binary is open for writing
  is now started again until it starts or the probe's two-minute bound ends.
  The waits between starts run from 100 ms, doubling to a one-second ceiling.
  It gave up after five starts, about 1.5 s of waits in all.
  A child forked while the binary was written holds the file open until it execs, which a loaded machine delays.
  Once the five starts ran out, the update was refused for good on a cause that says nothing about the binary.
  That is the failure the test showed: no wait for the refusal to lift, since the swap never got past the probe.
  The test now holds the binary open through five refused starts and checks the waits between them,
  so it fails where the starts are bounded by count.
- **`lymfarm serve -test-backoff <duration>`** replaces the dial loop's backoff, its first wait and its ceiling alike
  (`cmd/lymfarm/main.go`).
  Without the flag the backoff stays one second doubling to thirty.
- **`farmlisten.Options.DrainWait`** replaces the listener's drain wait: its one-second period and floor and its eight-second ceiling.
  `lym gate farm listen` sets it from `LYM_FARM_TEST_WAIT` (`farmlisten.TestWaitEnv`), a Go duration.
  The same value replaces `lym gate farm pair`'s wait for a replaced listener's drain, also one second doubling to eight.
  Unset, both keep their production waits; a value that is not a positive duration is warned about and ignored.
- **The gatecli farm flows run with 100 ms waits.**
  Every `lym` call they make carries the environment value, so the listener a call or a pair starts inherits it,
  and every farm server they start carries the flag.

## Design decisions

- The listener takes its wait from the environment, not a flag, because the flows never start it themselves:
  `lym gate test` and `lym gate farm pair` start it detached, and it inherits their environment.
  The farm server takes a flag, beside its other `-test-` flags, since the tests build its command line.
- The probe's retry is bounded by the probe's own bound rather than a count of starts,
  because the refusal ends when the last writer lets go, at a time no count predicts.
  The one-second ceiling keeps the retry within one wake a second.
- The redial floor, the connection heartbeat and silence bound, and the tier run's choice interval stay as they are:
  the flows wait out none of them on a passing run, and the choice interval was already settable.

## Measurements

Each run was `lym gate test --host local --tier 1 --no-carry ./internal/gatecli -- -count=1` on one machine.
The figure is the package time on go's `ok` line;
the load average is the one-minute figure read before and after each call.

| Side | Run | Package time | Load before | Load after |
|---|---|---|---|---|
| Before, `8f162500a` | 1 | 129.7 s | 27.0 | 33.2 |
| Before | 2 | 98.7 s | 33.8 | 44.0 |
| Before | 3 | 97.2 s | 42.9 | 34.6 |
| After, `6270f5b1a` | 1 | 82.0 s | 30.0 | 22.9 |
| After | 2 | 91.1 s | 22.9 | 28.4 |
| After | 3 | 81.2 s | 27.7 | 21.0 |

The median fell from 98.7 s to 82.0 s.
The after runs ran at a lower load, and the single farm flows' times swing by tens of seconds between runs of one side,
since the flows also wait for one another under the limit of three farm rigs at once and share the binaries' builds.
So the medians do not isolate what the shorter waits save.
Every run, before and after, passed with 1,115 tests passed and one skipped.

The package's `gate.package_budget_exempt` row of 150 s is a hub config setting and is not changed here.
All six runs fit within it; the after runs' longest is 91.1 s.

## Merge danger

**Door:** two-way
**Blast radius:** farm
