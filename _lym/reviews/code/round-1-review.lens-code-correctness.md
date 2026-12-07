```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on a concrete input, including failure cases, and checked the result.

**Cases run**

- `Store.InjectCommand` (`internal/creelengine/verbs.go:1135-1152`):
  - A program sending remote-control to a non-orch strand is queued. Correct.
  - A strand sending remote-control into its own session is queued; `checkMayAct` lets a strand act on itself, which the new test also shows. Correct.
  - A strand sending remote-control to another strand is refused with "only a program". Correct.
  - A strand sending `clear` to itself is refused. Correct.
  - EXTERNAL sending remote-control is refused. Correct.
  - A program sending `clear` to a non-orch strand is refused with "orch strand only". Correct.
  - A remote-control command with an empty argument goes to `command.validate()`, which is unchanged. Correct.
- `GoClient.WaitInject` (`internal/creelcli/goclient.go:206`):
  - When the inject has already settled before the wait connects, `addWaiterLocked` answers from `settledOutcomeLocked` at once (`pool.go:431-443`). Correct.
  - At the timeout it returns `ErrWaitTimeout` (`client.go:219`). Correct.
  - A dropped connection resumes as wait-inject (`client.go:237`). Correct.
- `HubPathOf`: an unknown or duplicated shortname gives `Lookup`'s refusal, which names the way forward; an unreadable state directory is wrapped. Correct.
- `strandRemoteControlVia` (`internal/reedengine/remotecontrol.go:50-64`):
  - No server: false, false, nil. Correct.
  - A listing error is wrapped. Correct.
  - A `\t` line with no name never matches a parsed name. Correct.
  - A CRLF line end is trimmed. Correct.
- `turnOnRemoteControlForStrand` (`internal/orchcli/remotecontrol.go:170-191`):
  - An unparseable name is refused. Correct.
  - An unreadable caller pane is refused. Correct.
  - A non-orch caller naming another strand is refused. Correct.
  - An orch naming any strand signs as the program. Correct.
  - A non-orch strand of hub A running from hub B's directory: **wrong** (finding 1).
  - An orch of hub A naming itself from hub B's directory: **wrong** (finding 2).
- `queueRemoteControl` (`remotecontrol.go:200-242`):
  - A strand no pane runs is refused. Correct.
  - A marked pane is refused. Correct.
  - A failed inject is wrapped. Correct.
  - A self call returns "queued". Correct.
  - An `ErrWaitTimeout` reports "queued" with a note. Correct.
  - Any other wait error fails. Correct.
  - An expired outcome fails. Correct.
  - An injected or unconfirmed outcome reads the mark. The delivery sets the mark inside `RunCommand` before `settleInject` journals and answers (`creelcli/delivery.go:216-229`, `deliver.go:431-442`), so the mark is in place when the wait returns. Correct.
  - A non-busy delivery error requeues until the TTL runs out, then reports expired. Correct.
  - Two calls before the mark is set: **duplicate command** (finding 3).
- `callerStrand`:
  - On Linux, a failed listing gives "unreadable". Correct.
  - Off Linux, an unset or unlisted `$LYM_STRAND_NAME` gives "". This is consistent with creel's environment identity. Correct.
  - Only the working directory's hub is consulted: see finding 1.
- `wireOtherHub`: an unknown shortname gives the lookup refusal. `NamedWorktree` and then `orchroute.Prime` read `PrimeName` from the hub. Correct.
- `hubOf`: for its own shortname it returns `c`. Without a recorded own shortname it falls back to a lookup, which still resolves. Correct.
- `remoteControlOnCmd` flags:
  - The click line (`--socket`, `--tmux`, `--client`) passes both flag groups. Correct.
  - `--strand x --client y` is refused as mutually exclusive. Correct.
  - `--strand ""` falls through to the click path with empty click flags: **NIT** (finding 4).
  - `--timeout 0` means `Call` has no limit, so the call waits until the outcome, or until the 10-minute TTL expires it. Acceptable.

**Findings**

1. **MEDIUM, design.** `internal/orchcli/remotecontrol.go:175-190` (`turnOnRemoteControlForStrand` and `callerStrand`).
   The caller is placed only among the strands of the hub its working directory resolves to.
   - A non-orch strand of hub A that runs `rc-on` from a worktree of hub B gets caller "". It signs as B's `REMOTECONTROL` program. B's daemon puts the peer in no B pane and accepts the program claim (`identity.go:91-92`). The strand can then turn on remote control for any strand of hub B, which breaks the "itself or an orch" limit.
   - The same strand naming itself from B's directory gets self=false and a program signer. Its own hub's daemon refuses that with `ErrProgramClaimInStrandPane` (`identity.go:79-84`), so a legitimate self request fails with a misleading error.
   - Evidence: `remotecontrol.go:175-190, 280-297`; `cli.go:307`; `identity.go:70-95`.
2. **LOW, design.** `internal/orchcli/remotecontrol.go:190`, the `self` decision.
   - self is `caller == strandName`, and `caller` comes only from the working directory's hub.
   - An orch of hub A that names itself from hub B's directory gets caller "", so self=false. The verb then waits for a command its own running turn holds back.
   - It blocks for the whole `--timeout` (3 minutes by default), then reports "queued".
   - Evidence: `remotecontrol.go:175-190`, `224-227`.
3. **LOW, design.** `internal/orchcli/remotecontrol.go:200-215` (`queueRemoteControl`).
   - The only guard against a repeat is the pane mark, which creel sets only after the command is typed and the session connects.
   - Two calls in a row each queue a remote-control command, such as a self call made twice in one turn, or an orch retrying after a "queued" timeout. The second is typed into a session that is already connected or connecting.
   - `Store.Queued` could show the pending command, but nothing checks it.
   - Evidence: `remotecontrol.go:201-215`; `delivery.go:216-229`.
4. **NIT, design.** `internal/orchcli/remotecontrol.go:377`.
   - `--strand ""` satisfies the one-required group, because the flag counts as set, but then takes the click branch with empty `--socket`, `--tmux` and `--client`.
   - It fails with a tmux client error instead of a refusal naming the empty strand.
   - Evidence: `remotecontrol.go:377-386, 400-406`.

I created no throwaway repositories.

**Tool calls**

1. `client.go:165-240` and `deliver.go:760-790` plus a grep for `settleInject`: how the wait call times out and resumes, and which paths settle an inject. My context lacked both.
2. `deliver.go:395-445` and the TTL constants: what each delivery outcome does to the inject (settle or requeue), and the default TTL.
3. `pool.go:420-470` and a grep for inject deletion: whether a wait on an already-settled inject is answered at once.
4. `orchroute.Prime`: whether `wireOtherHub`'s worktree named after the repository resolves the prime.
