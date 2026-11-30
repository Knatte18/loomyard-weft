```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged the proposals the fixer carried out as proposed for F32, F33 and F34.

**MEDIUM — card 7, `sleep 600` timeout-flag row** (`_lym/plan/07-farmserve-runs.md`, the row starting "a request whose command is `sleep 600`, over a session whose `overdueAfter` returns a wait that never fires").
- **Summary:** with the overdue end switched off and no deadline of its own, a broken runner timeout makes this row hang for the full `sleep 600` instead of failing within a bound. Before the fix, the overdue end at 5 s ended such a run with no result, so the row failed quickly.
- **Evidence:** card 7's file-wide values are a timeout of 1 s and a grace of 2 s. The rewritten row sets `overdueAfter` to never fire and states no deadline on `run`'s return. The dialer and cancel rows each state one ("a deadline of a minute", "a deadline of 30 s"). Only the runner's own timeout can end this run. If that timeout is broken, `run` returns after about 600 s, past any reasonable tier timeout, so the gate's kill shows up instead of a named assertion failure.
- **Change:** give the row a deadline of a minute on `run`'s return.

**LOW — card 9, `FarmLease.Run` paragraph** (`_lym/plan/09-farm-lease-socket.md`, the changed sentence "reading the socket while it writes the tree, so a drain's refusal that arrives mid-upload closes the socket, which ends a write `tree` is blocked in").
- **Summary:** closing the socket makes `tree`'s write fail. The same paragraph still says "an error from `tree` before the run started returns that error", so it does not say whether `Run` returns the tree error or the `*FarmRefusal`.
- **Evidence:**
  - Card 11 handles both as `fallback`, but the cause line differs: a failed tree send versus the drain.
  - The widened `TestSocket` drain row expects "the same refusal" from a client whose tree function blocks, so the row depends on the refusal winning, and the card does not state that it does.
- **Change:** state that a refusal received during the upload takes precedence over the tree error it causes.

No finding on F33's drain bound or on F34's backoff and `fswatch` wake:
- Card 6:47 says a runner whose input closed writes no result. That matches the empty `FrameRunEnd` the reworked `dialer.serve` row expects.
- `gate.farm.listen` must be set before the listener runs, so `gateslot.ConfigFiles` includes the machine file when `DrainFiles` is computed.

Tool calls:
1. Read `gateslot.ConfigFiles` (`internal/gateslot/config.go:221`) and grepped card 6 for stdin handling. My context showed neither which files `ConfigFiles` returns nor whether a runner whose input closed writes a result.
