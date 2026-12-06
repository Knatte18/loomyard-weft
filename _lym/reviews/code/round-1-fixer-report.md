---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed sort kept an agent with a zero Start after the timed ones, which lets a fork whose transcript is not found lose the final status to a timed recovery. The fix sorts by Start only when every agent's start is known, and otherwise keeps record order, forks before recoveries. The proposed test row is added as the later fork finishing a batch that also holds a recovery."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed names-as-live change is made, with the live list drawn from Weaver attempts with no outcome and webster's running recovery. It is widened so a session read as live is parsed once more on the next read, since a session that stops being live between two reads would otherwise keep figures read before its last writes. The proposed live parameter documentation is kept."
  - id: F8
    disposition: fixed
---

## What changed

Commit `a064a4b9d` (F1, F2, F3, F6, F7, F8, one group since each changes `internal/battencli/overviewweave.go` or its test):

- F1: `weaverAgents` gives each attempt the earliest unused session carrying its strand name that started from the attempt's `BeganAt` up to the next attempt's `BeganAt`, through `attemptSession`.
  `BeganAt` is stamped before the attempt's strand starts (`internal/weaverengine/run.go:440`, spawn at 489) and RFC 3339 truncates down, so the window's lower bound holds.
  No session serves two attempts.
- F2: `TestWeaverAgents`, `TestWebsterAgents` and the in-memory-reader cache test are replaced by one table test, `TestImplementerAgents`, over both implementers.
  Sessions are battencli's own `sessionFigures` values.
  Each implementer's state is written with its engine's `SaveState` and read back with its `LoadState` before the attribution runs.
  The cache test and its `countingTranscripts` fake are dropped, as the finding allows; the commit carries a `Loosened-Check` line for it.
- F3: `agentsOfBatch` lists a batch's forks and recoveries by start and gives the terminal status to the agent that began last.
  The table test has a row for a batch re-begun as a fork after a recovery.
- F6: `masterAgent` adds the own tokens and the earliest start of each earlier master session a batch record names, with a test row.
- F7: `weaverLive` and `websterLive` name the sessions of agents still running, `isLive` matches by id or strand name, and `read` documents it.
- F8: the master line is labelled `master`; `overview_test.go` expects it with its padding.

Commit `0ec01f36c` (F5): the runs-strand passage of `docs/overview.md` names the tokens, the card count and the agent lines.

Commit `7adde35a4` (fork findings, `internal/battencli/overviewweave.go` and its test):
a batch with an agent of unknown start keeps record order, and a session read as live is parsed once more after it stops being live.
The table test gains a row for a recovery running after a fork whose transcript is not found.

Commit `2a50c95aa` (fork finding): `internal/beamcli/doc.go` names the card count and the unknown token cell of the status section's batch lines.

Uncommitted by rule, since `_lym` is the loop's: `_lym/landing/summary.md` (F4 and the statements the changes made stale).
`lym loom validate-description` passes.
`lym loom lint-comments` passes, and `lym gate test ./internal/battencli ./internal/beamcli` passes at tier0.

Red-checks, each run with `lym gate test ./internal/battencli -- -run TestImplementerAgents` and restored afterwards, with `git status` clean:

- `TestImplementerAgents`, Weaver row: removing the window, used-session and name conditions from `attemptSession` fails the row, the attempts taking the last same-named session.
- `TestImplementerAgents`, webster row: removing the sort in `agentsOfBatch` fails it, batch 4 listing its fork before its recovery with the status on the recovery; removing the earlier master's tokens from `masterAgent` fails the master mismatch.
- `TestImplementerAgents`, batch 5 of the webster row: replacing the unknown-start guard with an unconditional sort fails it, the unknown-start fork sorting last and taking the running state.
- Not red-checked: the `live` lists and `isLive`, which no test pins, since the cache test is dropped as F2 allows.

## Self-check

- fix-code-correctness, LOW: a fork with an unknown start sorts after a timed recovery and takes its status. Fixed differently from the review's proposal; see the F3 entry (record order when any start is unknown).
- fix-consistency: no findings.
- fix-proposal, LOW: `weaverLive` and `websterLive` stop naming a session as it ends, so its last figures can freeze. Fixed: a session read as live is parsed once more (see F7).
- fix-affected-set, MEDIUM: `internal/beamcli/doc.go:235` still describes the status section's batch lines without the card count and token cell. Fixed in `2a50c95aa`.

## Disputed

None.

## Deferred

None.

## Rulings

None.
