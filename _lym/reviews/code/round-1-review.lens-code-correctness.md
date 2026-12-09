```yaml
lens: code-correctness
outcome: reported
```

I reviewed the diff through the code-correctness lens: I traced each added or changed function and branch with concrete inputs. I found two MEDIUM and four LOW findings, and no BLOCKING one.

**Functions and branches traced:**
- `hostwait.Gate.Wait`:
  - empty host returns 0 — correct.
  - missing record: zero `Until`, no wait — correct.
  - standing wait: sleeps the remainder, reads the record again and returns `FirstWait` — correct.
  - corrupt record: returns `ErrDecode` on every call — see finding 2.
- `afterNetworkFailure`:
  - first failure (zero record) waits `FirstWait` — correct.
  - second failure started after `Since` doubles the wait — correct.
  - seventh failure stops at `LongestWait` — correct.
  - failure of a call started before `Since` changes nothing — correct.
  - race between reading the wait and capturing `started` — see finding 3.
- `Gate.NoteNetworkFailure`:
  - empty host notes nothing — correct.
  - corrupt record: `UpdateJSON` aborts before mutate, so nothing is written — see finding 2.
- `Gate.NoteSuccess`:
  - no wait standing writes nothing — correct.
  - standing wait is cleared to `Record{}` — correct.
  - corrupt record: the read fails and the wait never clears — see finding 2.
- `HostOf`, all correct:
  - https, ssh and scp-like URLs; user and port; uppercase host.
  - `[::1]`, `127.0.0.1` and `localhost` give empty.
  - `file://`, `C:\`, `C:/`, `../x`, empty string and `ext::/tmp/x` give empty.
  - `ext::ssh://h` gives empty (opaque URL).
- `remoteHost` / `repositoryArg`:
  - `push origin ref` reads origin's configured URL — correct.
  - `fetch` with no repository falls back to origin — correct.
  - `clone --depth 1 … -- url dest` and `clone --filter=tree:0 -- url` give the URL — correct.
  - `ls-remote --heads https://…` — correct.
  - `.` as a remote name: `git config` fails, giving empty — correct.
  - `push -u origin b` is read as reaching repository `b` — wrong, see finding 4.
  - a remote with a `pushurl` or a matching `insteadOf` gives the fetch URL's host — wrong, see finding 6.
- `configuredURL`: a missing key or an error gives empty — correct.
- `awaitHost`, all correct:
  - empty host is not gated.
  - a gate that cannot be built is logged and not gated.
  - an unreadable wait is logged and the call is gated.
- `noteHostOutcome`, all correct:
  - exit 0 notes success.
  - a twice-stalled `GitError` (Timeout set) notes a network failure.
  - exit 128 with a "connection reset" stderr notes a network failure.
  - exit 1 with a "rejected" stderr notes nothing.
  - a git that never ran (non-GitError) notes nothing.
- `runCoreWithin` / `runRemote`:
  - local subcommand is unchanged — correct.
  - remote subcommand: pause gate, then host wait, then `started`, then run — correct apart from where `started` is captured, see finding 3.
  - stall retry is unchanged — correct.
- `subcommand` / `subcommandAt`:
  - empty args give `""` / -1 — correct.
  - `-c k=v push` gives index 2 — correct.
- `pushledger.MarkMilestone`:
  - an earlier time leaves the record — correct.
  - a later time writes it — correct.
  - empty ledger: directory created, mark written — correct.
- `LastMilestone`: missing file reads zero — correct.
- `readEntries`: skips `milestone.json` — correct.
- `runpusher.MarkMilestone`: sets the push-now mark on the entry, then marks the milestone — correct.
- `StartMilestone`:
  - skipped process does nothing — correct.
  - failed ledger write starts no pusher — see finding 5.
- `awaitDue`:
  - push-now entry is due at once — correct, but no milestone is marked, see finding 1.
  - not yet due: waits and reads again — correct.
  - wait ending past its due time ends it — correct.
  - an attempt that marks: `MarkMilestone(now)` — correct.
- `nextDue`, records target:
  - milestone at or after `FirstOwed` and after `LastAttempt` is due now — correct.
  - milestone before `FirstOwed` is due at `FirstOwed` + max age and marks — correct.
  - after a landed push with the tip moved, due at `LastAttempt` + max age — correct.
  - with `LastFailure` set, a retry at `LastAttempt` + interval with no mark — correct.
  - board or landing target without a failure is due at once and marks — correct.
- `recordAttempt`:
  - network failure keeps the base interval and sets `LastFailure` — correct.
  - other owed failure doubles up to the ceiling — correct.
  - landed push resets the interval — correct.
- `waitForWake`:
  - a milestone event's `Name` is the base name, compared with `milestone.json` — correct (`fswatch.go:16-17,88`).
  - a closed channel falls back to the timer — correct.
- `PushTiming.MaxAge`: 10 min becomes 600s; 0 is floored to 1s with a warning — correct (`config.go:75-87`).

**Findings:**

1. **MEDIUM, design** — `internal/runpusher/run.go:509-511` (`awaitDue`). An attempt woken by a push-now mark returns before `nextDue`, so it never marks a milestone. A landing's push sets that mark, through `PushLanded` in `internal/battencli/land.go:160-163` and through `markPushNow` in `landLocally` in `internal/loomcli/landingdeps.go:1142-1146`. So the landing target's and the parent pair's pushes after a landing start no hub-wide round. This contradicts the doc's "so do the attempts of the board and the landing target" (`internal/runpusher/doc.go:21`) and the summary's "each such push also marks a milestone".

2. **MEDIUM, design** — `internal/hostwait/hostwait.go:433-435,456-458,484-486`. A corrupt host-wait record never heals:
   - `Wait` fails on every call, and the caller goes ahead.
   - `NoteNetworkFailure` uses `state.UpdateJSON`, which aborts on a decode error and writes nothing (`internal/state/state.go:157-175`).
   - `NoteSuccess` fails its read and never clears the record.

   That host's machine-wide wait stays off for good, with only a warning logged on each call.

3. **LOW, design** — `internal/gitexec/gitexec.go:265-266`. `started` is taken after `awaitHost` has read the wait. Another process's failure noted in that gap gets `Since` earlier than this call's `started`. This call's failure then doubles the wait even though it was already in flight when that failure was noted. Taking `started` before `awaitHost`'s read, or returning the read time from it, closes the gap.

4. **LOW, design** — `internal/gitexec/hostgate.go:24-27`. `valueOptions` holds `-u`, which takes a value only for clone (`--upload-pack`). For push it is `--set-upstream`, and for fetch it is `--update-head-ok`; neither takes a value. So `git push -u origin b` reads `b` as the repository, gives no host and runs ungated. No production call passes `-u` today: the `push -u` grep matched only `internal/burlerengine/cluster.go:320`, which is not a git call.

5. **LOW, design** — `internal/runpusher/start.go:115-117`. When the ledger write in `MarkMilestone` fails, `StartMilestone` returns before `s.start`. The transition's pusher then does not start at all, where plain `Start` used to start it whatever happened. The commit seams only log it and wait for the next tick (`commitstatus.go:175-178`, `wiring.go:233-236`).

6. **LOW, design** — `internal/gitexec/hostgate.go:73`. `configuredURL` reads only `remote.&lt;name&gt;.url`. A push to a remote whose `pushurl` names another host, or whose URL an `insteadOf` rewrites, is gated and recorded against the wrong host.

**Tool calls:**
1. `fabricengine/config.go` `floored`, `fswatch` `Event.Name`, a grep for `push -u` / `--set-upstream` use, and `pauserecord.Network` — to check max-age flooring, the milestone event name compare, the `-u` misparse and the pause gate around the host wait; none of these were in my context.
2. A grep for readers of the pause gate's in-flight markers — to see whether a host-wait sleep holds a pause drain; it was inconclusive, so I raised no finding.

I created no throwaway repositories.
