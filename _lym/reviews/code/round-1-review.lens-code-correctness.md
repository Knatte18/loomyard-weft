```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness review of `60beb0e38..HEAD`, read-only.

## List: function or branch, case run, result

**gitexec**
- `runAttempt`, local call: no stdin, git exits 1. Returns exit code 1 with a nil err, as at the base. Correct.
- `runAttempt`, `confinedArgs` or `RealGit` fails: returns -1 and the err before any spawn. Correct.
- `runAttempt`, remote call:
  - Trace file creation fails: returns the err and starts no git. Correct.
  - `stallBound >= deadline`: no timer is armed. Correct.
  - Trace empty at the bound: reports stalled. Correct.
  - Deadline passes: returns a `GitError` with `Timeout`. Correct.
- `createPacketTraceFile`, close fails: the file is removed and the err wrapped. Correct.

**gitrepo and planglyph**
- `MergeTree`: exit 0, exit 1 and another exit code. Same arguments and results as the base without a private object dir. Correct.
- `quarryGit.run`: signal-ended git (-1) is recorded as a failure, exit 128 is not. Exit above 128 is no longer recorded. The base comment says no call of quarry's makes a usage error. Correct.

**lymnet/farmlisten**
- `readPeer`: pidfd handed out, reaped peer (EINVAL, ESRCH), ENOPROTOOPT. Correct.
- `readPeer`, any other error such as EMFILE: returns an empty peer with the err. Its caller mishandles that, see finding 1.
- `exitedPeerRefusal`: reaped peer, exited pidfd and a poll error are all refused. Correct.
- `exitedPeerRefusal`, empty peer after a failed read: returns "". **Not correct**, finding 1.
- `answerRepin`: a wrong protocol and an exited peer are refused. An unreadable peer is accepted. **Not correct**, finding 1.

**creelengine and creelcli**
- `resolve`: an unreadable peer, a gone peer and a poll error are all refused, as at the base. Correct.
- `post --parent`: `parentReceiver` fails, and nothing is posted. On success the name and fallback are passed and the printed `receiver` is the resolved name. Correct.
- `VerbPost` with and without `Wait`: receiver and fallback come from the request. Correct.
- `slackRelayCheck` from `post` and `relayReplyCheck`: nil bridge, program sender, non-relay receiver and a refusing bridge. Correct.
- `ReplyWith`, store failure: returns the err and notes no relay state. Correct.
- `postMachine` and `replyAcrossMachinesLocked`, append fails: returns the err and sets no `machineWake`. Correct.
- `Deliver` and `DeliverMachine`: held, clash, unconfirmed and confirmed mail. Correct.
- `Confirm`: same tuple less `Tented`. Correct.
- `noticeReturnedLocked`: empty and set `receivingMachine`. Correct.
- `MachineEnvelopeWidth`: empty and set `deliveredTo`. Correct.

**slackengine and slackcli**
- `ParseBridgeMessage`: 3 fields rejected, 4 accepted, 6 with reply-to and delivered-to accepted, 7 rejected. Correct.
- `replyHook`, post fails: warns and returns the err. Correct.

**Landing and records**
- `StepAfterRecordCommit`: stopped, failed, unchanged, push. Correct.
- `openForReview`, `prOpen`, `prUpdate`, `prClose`, `landUnderLock`, `landingForDecision`, `dropRecordedPullRequest`, `closeRecordedPullRequest`, `openPullRequest`: each goes on to the step it took outside a tent. Correct.
- `closeOpenPullRequest`: gone, not found, not open, open, close failure. Correct.

**Refusals and starts**
- `refuseGrant` and `refuseAgentTrustedLoginsWrite`: empty and set strand name. Correct.
- `autorunApproveVerb`: set strand is refused, empty goes on. Correct.
- `importNextStep`: 0 closes the issue, 1 answers recorded. `intakeImport` with a failed close carries the `close` payload. Correct.
- `runpusher.start`, `SpawnSync`, `SpawnStatusPush`, `DobbyStart.Spawn`, and the farm start, pair and listen verbs: go straight to the outside-a-tent path. Correct.
- `fabric add`: a nil push error records both push events. Correct.

**The rest**
- `beamParentTips`: empty upstream skips the fetch, a failed fetch is returned. Correct.
- `CheckToken`, `CredentialDir`, `NewWithBaseURL("", nil)`, `RoundTrip`: no token, failed migration, default transport. Correct.
- `missingCapabilitySkip`: the only surviving "unprivileged ... namespace" skip names a PID namespace, which still matches. Correct.
- `addAccountConfigDirs`, no accounts or a failed registry read: goes on to the retired and recorded directories. Correct.
- `SetRevival(RevivalFilter(...))`: a plain line is correct. A line stored with a tenter wrap is **not correct**, finding 2.

## Findings

**1. MEDIUM, `design`: `lymnet/farmlisten/socket.go`, `serveClient` (the `readPeer` error branch)**
- **Summary:** a gate call or repin whose peer cannot be read is now served, where it was refused.
- **Case:** `SO_PEERPIDFD` fails with EMFILE.
  1. `readPeer` returns an empty `socketPeer` and an err, and `serveClient` only logs it.
  2. `gone()` sees a nil pidfd and `reaped == false`, so it answers false with no error.
  3. `exitedPeerRefusal` returns "", so the lease is admitted. `answerRepin` takes a repin the same way.
- **Why it is wrong:** the base set `peer.tented = true` here, so both requests were refused outside a tent too. The key says each command keeps its behaviour outside a tent. The function's own comment says it refuses a peer that "cannot be told to run". creel's `resolve` still refuses on the same error.
- **Caveat:** the change description names this as a choice.
- **Evidence:** `lymnet/farmlisten/socket.go` (`serveClient`, `exitedPeerRefusal`), `lymnet/farmlisten/peer_linux.go` (`readPeer`, `gone`), `lymnet/farmlisten/repin.go` (`answerRepin`), and the base diff of `socket.go`.

**2. LOW, `design`: `internal/reedcli/cli.go`, `wireLocation`, and `internal/battencli/wire.go`, `wire`**
- **Summary:** resuming a strand whose stored pane line still opens with a tenter wrap now replays `lym tenter …`, a command that no longer exists.
- **Case:** the stored line is a tenter wrap around the engine's launch line. The base's `shuttleengine.Revival` unwrapped it before the filter ran. Now `RevivalFilter` gets the wrapped line and nothing removes the wrap. The base comment also warns that an edit inside a wrap can break its quoting.
- **Caveat:** this affects only strands stored by an older build, and the change description lists it as a limit.
- **Evidence:** `internal/reedcli/cli.go:130`, `internal/battencli/wire.go:1382`, and the base's `internal/shuttleengine/revival.go`.

## Tool calls
1. Diff of farmlisten, slackengine, beamcli, orchroute, hubview and reedengine: I needed the base's branches beside the HEAD code, which my context held only as a summary.
2. Diff of creelcli and creelengine, and `slackpost.go`: same reason, and `slackRelayCheck`'s body had not been shown.
3. Diff of the remaining production packages, and `intake.go`'s import: same reason.
4. Read of call 2's saved output, which was cut in the reply.
5. Read of call 3's saved output, which was cut in the reply.
6. Search of skip reasons and orphaned symbols, and the base's `revival.go`: the deleted file and the surviving skip texts were not in my context.

I made no throwaway repository and changed no file.
