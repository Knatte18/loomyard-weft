# farmserve TestUpdate active-run case fails now and then in a landing gate

`farmserve-update-grant-flake` · Task · bug, farm

Depends on: [`language-table-farm`](design-language-table-farm.md)

## Seen (board tidy 20261205T162940Z)

`TestUpdate/ACallerOfAnotherBuildUpdatesTheFarmOnceItsActiveRunEndsAndHoldsEveryNewGrantTillThen` (tier2, `internal/farmserve`) failed in the landing gate of `farm-rootmode-uidmap-refused` (`b2c5896f0`), and the landing went through on a rerun.

## Seen (board tidy 20261205T175408Z)

`TestRunnerMode/TheResultCarriesWhatTheAttemptFound/ACPUWatchdogQuit` (`internal/farmserve`) failed in the landing gate of `slack-action-lines-only` (`8a28b6c4b`), and passed on a second run of the same head.

## Idea

Find what each case races with and make it hold, or say why it cannot.
