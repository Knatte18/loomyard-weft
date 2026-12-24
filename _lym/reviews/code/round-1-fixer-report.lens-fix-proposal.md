```yaml
lens: fix-proposal
outcome: reported
```

I checked the fix-proposal lens: the findings fixed as proposed, challenged for whether each proposal is right. F1 was not fully carried out.

1. **MEDIUM**: `docs/gate-farm.md`, "Settings the Windows script leaves alone" (F1).
   The second half of F1's fix was not applied.
   Line 640 still reads "`memory` is the operator's own above that target: a larger value stays, and the RAM root grows with it."
   The fix asked for a line saying a set `memory` stays the operator's own, larger or smaller than the target, that the RAM root follows it, and that it never goes below its least size.

2. **MEDIUM**: `internal/peercli/cli.go`, `join` Long (F8 proposal).
   The text says the awaiting join "records the role … ; a list naming an unlinked machine is recorded by the same join after the script".
   This implies the role is recorded and only the list waits.
   `runJoinNamingUnread` records nothing at all.
   It is also wrong for `--ssh` or `join &lt;machine&gt;`: there `planSSHJoin` refuses with "leave it out, and name it in a join once it is linked".

3. **MEDIUM**: `lymnet/farmserve/peerruns.go`, the no-missing-step line (F6 proposal).
   It sends the operator to "the farm server's start.log".
   On an own-user machine with systemd the server runs as a unit, and `start.log` is written only by `startOwnUserServer` in `lymnet/farmserve/unitstarts.go`, which spawns the server directly.
   I found no `StandardOutput` or `StandardError` setting in `farmserve`, so a unit's output goes to the journal.
   That is the case of the missing subuid entry the finding names, where `start.log` would not name the cause.
   The farm-user path, `/var/lib/lymfarm/start.log`, is not affected.

4. **LOW**: `docs/gate-farm.md`, "Moving machines an earlier build linked", step 2 (F9 proposal).
   "On a WSL machine whose Windows script lags, the join restarts nothing" is too broad.
   The join restarts nothing only while it awaits the script, meaning no script feeds the status, with no own `tailscale` and outside own-user mode.
   A WSL farm with its own `tailscale`, or with a revision-4 script lagging on RAM root size or farm setup, gets both the script named and a restart.

I found nothing wrong in the F3, F4, F5, F7 or F10 proposals.

Tool calls:
- Read `setuprecord.go`, grepped `farmserve` and `netdirs` for the start log and unit output settings, and grepped `docs/gate-farm.md` for line 638's text: `FeedsStatus`, the log's writer and the current line were not in my context.
- Read `statusFeedRevision` and `startOwnUserServer` in `unitstarts.go`: neither was in my context.
- Grepped `windowssetup.go` for `peer start`: I had not seen whether both script forms end with it. Both do.

I created no throwaway repositories.
