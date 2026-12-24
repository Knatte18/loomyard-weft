```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code and text this fix round changed.

1. **MEDIUM: F1 is only half applied.** `docs/gate-farm.md:640` was not rewritten. It still reads "`memory` is the operator's own above that target: a larger value stays, and the RAM root grows with it."
   - The F1 `fix` key asked for this line to say that a set `memory` stays the operator's own, larger or smaller than the target. It also asked it to say that the RAM root follows it and never goes below its least size.
   - As it stands, it implies a smaller value is not the operator's own, which the rewritten lines above it and the script contradict.
   - Commit `07e35a4f4` claims to fix F1.

2. **MEDIUM: the `join` help is wrong for a join over SSH** (`internal/peercli/cli.go`, "a list naming an unlinked machine is recorded by the same join after the script").
   - Take an awaiting WSL machine running `lym peer join --ssh op@septim --farm-for septim`, with septim not linked yet. `planSSHJoin` counts septim as found and records the list on that yes, with no second join.
   - If the list names a third unlinked machine, the join is refused with "leave it out, and name it in a join once it is linked". The answer there is not "the same join after the script".
   - The sentence holds only for a join with no `--ssh` and no machine argument.

3. **LOW: the new step 2 and step 3 text is too broad** (`docs/gate-farm.md`, "Moving machines an earlier build linked").
   - "On a WSL machine whose Windows script lags, the join restarts nothing": `awaitsWindowsScript` tests only `FeedsStatus()`, which is revision &gt;= 4. A revision-4 script can still lag, on its port, a missing farm setup or the RAM root size. That join restarts the service and names the script.
   - "On a WSL farm, first run the Windows script the join prints": an own-user WSL farm gets no Windows script.

I found nothing wrong in the Go behaviour of `feedWayForward`, the `&lt;distro&gt;` placeholder in `farmwatch.go`, the new `WatchLines` line or the release-key branch in `finishJoin`. No tests were added.

Tool calls (1 of 6):
- One Bash read of `FeedsStatus` with its revision constants, the unrewritten `memory` line in `docs/gate-farm.md` and `windowsHostPath`. My context did not show the revision test, or the doc line as it stands after the edit.

I created no throwaway repository.
