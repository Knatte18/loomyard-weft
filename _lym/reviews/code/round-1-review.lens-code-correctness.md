```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's added and changed functions and branches.

**Functions and branches run**

| Function or branch | Case run | Result |
|---|---|---|
| `Client.Broker` | no daemon, old daemon, drop after write, cap 0 | correct |
| `dispatch` ToParent, `awaitOutcome` | nil resolver, tented-receiver refusal (still applied in `PostWith`) | correct |
| `postCmd` `--parent` tented | daemon reconnect during `--wait` | F12 |
| `daemonParentReceiver`, `ParentOf`, `parentPostRouting` | unknown strand, program sender | correct |
| `orchroute.Live` tented | no strand recorded | correct |
| `startBrokered` | host records a failed result before any strand | F3 |
| `startBrokered`, `brokeredRun` | ticket `RunDir` | F6 |
| `attachBrokered`, `runningMatch` | no files, one match, two matches | correct |
| `join` | `List` error | F8 |
| `join` | run listed `Ended` | F9 |
| `waitBrokered` after `startBrokered` | join cap | F10 |
| `resultOfBrokered` | done ungated run | F13 |
| `stopBrokeredStrand`, `Run.Stop`, `StopStrand` | listed GUID, unlisted GUID | correct against card 2 |
| `stepStopRunner` → `StopStepRuns` | tented, one live step run | F4 |
| `openBrokered` | failed result | correct |
| `BrokerReed` methods, `Access` | outside and inside a tent, nil dial | correct |
| `strandbroker.Client`, `specOf`, `resultOf`, run strand read and write | refused fields, empty verdict | correct |
| `brokeredRuns` strand read | unreadable file | correct |
| `runBrokeredUngatedStart` | spec with no output file | F5 |
| `runBrokeredUngatedStart` | provider never ready | F7 |
| `tentedStep` | step envelope with `ok:false` | F2 |
| `brokeredArbiter` | fresh stop | F1 |
| `tentedStart`, `recordedFailure`, `tentedStartFields` | joined, failed, Go driver | correct |
| `tentedResume` | `--why` given | F11 |
| `runTented` | `--fresh`, unreadable answer | correct |
| `joinCmd` | error, non-done outcome | correct |
| reedcli and orchcli tented wiring, areacli refusals, batten, gate, weaver, burler wiring, `shedarbiter` short-circuits | nil and refusal cases | correct |

**Findings**

**F1. BLOCKING, design. The tented arbiter always fails.**
- Location: `internal/loomcli/arbiter.go`, `brokeredArbiter`.
- It calls `RunKind(loom-arbiter, worktree, 0)`, and the host runner reads `ArbiterAttemptDir(location, runID, 0)` with `ReadArbiterAttempt`, taking its envelope and report paths from that record.
- Attempts are numbered from 1 (`shedarbiter/call.go:327-329`), so `attempt-0` never exists and the read errors with "has no attempt.json" (`loomengine/arbiter.go:120`).
- The record for a fresh stop is only created by `Settle`, which the tent short-circuits, and the tented `--envelope` and `--report` arguments are dropped.
- Evidence: `loomcli/brokerrun.go:207`.

**F2. BLOCKING, design. A failed `lym loom step` exits 0 inside a tent.**
- Location: `internal/loomcli/tented.go`, `tentedStep`.
- `runBrokeredLoomStep` records outcome done with whatever envelope `RunUntilStop` printed and discards its exit code (`driverStep`, `drivewiring.go:430`).
- `tentedStep` then returns 0 whenever `result.Error` is empty, including for an `ok:false` envelope that exits 1 on the host.
- Evidence: `loomcli/brokerrun.go:191-195`.

**F3. BLOCKING, design. A failed brokered start is reported as success.**
- Location: `internal/shuttleengine/brokered.go`, `startBrokered`.
- When the host runner records a failure before any strand exists (no tenter, launch failure, provider never ready), `join` returns on `Result != nil` and `brokeredRun` returns a handle with an empty strand GUID and a nil error.
- `StartSession`, so `lym shuttle agent`, answers `ok` with an empty guid.
- `intakeagent` records an agent with no strand.
- `gatefixer.SpawnOrAttach` replaces the host's error with a `FindRun("")` failure joined with "outside this caller's scope".
- Only `openBrokered` checks for this.
- Evidence: `brokered.go` `strandListedOrResultRecorded` and `brokeredRun`.

**F4. BLOCKING, design. Step stops inside a tent record the run stopped and leave the agent running.**
- Location: `internal/loomcli/looparm.go`, `stepStopRunner` (the path into `shuttleengine` `stopStepRunsWhere`).
- On the brokered runner, `StopStepRuns` and `StopOrphanedStepRuns` call `stopRecorded`, which writes `stopped` into `run.json` and then calls `removeStrandIfPresent(r.reed, …)`.
- `BrokerReed.Status` lists the live strand, so `BrokerReed.RemoveStrand` is called and returns `ErrNoBrokerRequest`.
- No `End` is ever sent. Card 8 says every caller stops through a broker end.
- Evidence: `shuttleengine/stop.go:221-226` and `:293-305`.

**F5. BLOCKING, design. A tented `open` or `agent` can join another session instead of starting one.**
- Location: `internal/loomcli/brokerrun.go`, `runBrokeredUngatedStart`.
- `ProbeGated` has no guard for an empty output set. `collectAttachCandidates` uses `outputFilesSetEqual`, and empty equals empty.
- With one live no-output session in the worktree, the host attaches to it, writes its strand as this run's strand and starts nothing. With several, it refuses.
- The client-side rule in the same diff says a spec with no output file matches nothing.
- Evidence: `shuttleengine/attach.go:98-118` and `:456-485`.

**F6. MEDIUM, design. A brokered handle's run directory is the shuttle runs root.**
- Location: `internal/shuttleengine/brokered.go`, `startBrokered` and `brokeredRun`.
- The broker answers the run root in `ShuttleRunDir` (`strandbroker/handlereffects.go` `spawnRunner`).
- Because `runDir` is then non-empty, the strand's `RunDir` lookup is skipped.
- So `Run.RunDir()`, `OpenResult.RunDir` and the cap error's identity fields name the root.

**F7. MEDIUM, design. The host runner now loses the not-ready outcome.**
- Location: `internal/loomcli/brokerrun.go`, `runBrokeredUngatedStart`.
- `Run` turned `ErrNotStarted` into a result with outcome died or timeout and its run directory.
- `StartGated` returns an error, so the recorded result is `failed` with no `ShuttleRunDir`.
- A tented caller cannot see `NotStarted` or `ErrSetupScreen`, so `gatefixer`'s `markTransient` retries a setup screen.
- Evidence: `shuttleengine/run.go` `RunGated`.

**F8. MEDIUM, design. A join's `List` failure does not name the run.**
- Location: `internal/shuttleengine/brokered.go`, `join`.
- `List` errors are returned bare, including the drop after the write when the daemon exits on a binary replace, which `Client.Broker` does not retry.
- A long join then ends with text telling the caller to "take the run's id from a list", and no id. A read-only `list` is safe to retry.

**F9. MEDIUM, design. A finished run can be read as ended with no result.**
- Location: `internal/strandbroker/handlerfacts.go`, `brokeredRuns`, consumed by `join`.
- `result.json` is read first, then the strand file (added by this diff), then runner liveness.
- A runner that writes its result and exits in between lists as `Ended`, so the join fails with "start it again" for a successful run, which invites a duplicate agent.
- Liveness needs to be read before the result.

**F10. MEDIUM, design. One blocking tented call can wait two keep-warm caps.**
- Location: `internal/shuttleengine/brokered.go`, `join`.
- `startBrokered` joins until the strand is listed, then `Wait` joins again with a fresh deadline.
- `lym shuttle run` therefore blocks for startup time plus the whole cap, past the keep-warm bound (`PATTERN-daemon-wakeups`).

**F11. MEDIUM, design. A tented `lym loom resume` drops `--why` silently.**
- Location: `internal/loomcli/resume.go`, the tented branch.
- `tentedResume` takes neither `why` nor `noWait`, the relaunch request carries neither, and the host's `runBrokeredLoomResume` uses neither.
- The success envelope is also `{stop_report}` instead of the host verb's fields.

**F12. LOW, design. `post --parent --wait` can print an empty receiver.**
- Location: `internal/creelcli/cli.go`, `postCmd`.
- After a daemon reconnect, the client resumes with `wait-reply`, whose response has no `Receiver`, and `receiver = resp.Receiver` then prints `""`.
- Evidence: `creelengine/client.go` `resume`.

**F13. LOW, design. A tented `lym shuttle run` answers empty identity fields.**
- Location: `internal/shuttleengine/brokered.go`, `resultOfBrokered`.
- `sessionId` and `lastAssistantMessage` are always empty, and `apiError` and `deathCause` are dropped, because `RunResult` records none of them.

**Tool calls**
1. `loomengine` arbiter attempt read, `ArbiterAttemptDir`, the server's receiver checks: none of these were in context.
2. `normalizeAttachSpec`, `collectAttachCandidates`, `allOutputFilesExist`: only the attach entry points had been read.
3. The rest of `stepstop.go` and refused-field setters in spec builders: the step-stop loop body was cut off.
4. The attach candidate gate, `stopRecorded`, attempt numbering: one hop beyond what was read.
5. An empty-output guard in `attach.go` and `removeStrandIfPresent`: needed to confirm F4 and F5.

I created no throwaway repository.
