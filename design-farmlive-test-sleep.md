# Cut the sleeps in internal/farmlive's tests

`farmlive-test-sleep` · Task · enhancement, gate, testkit · running · Code-Burler-Review

## Goal

`internal/farmlive` is the costliest package in tier 1 and the second in tier 2 by `lym gate report`'s `package_costs`,
and most of its time is `sleep_seconds`.
Replace each fixed sleep or poll interval in its tests with a wait on the event it stands for,
such as a channel, a listener's ready signal or an injected clock.

## Measure

State the package's `sleep_seconds` and CPU per tier before and after, from `lym gate report`'s latest rows.

## Limits

- Every test keeps what it proves against a real listener; nothing replaced by recorded behaviour.
- Add no test function.
