```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with a concrete input and checked the result.

**Per function or branch: the case I ran, and whether it is correct**

- **`detachFromPane`, normal start** (`area_test.go:178-184`).
  - Case: `command = "'lym' beam dobby '<prime>'"`, `r.detached` 0 → 1, so the stem is `<hub>/probe/detached1`.
  - `writeFile` runs `mkdirAll` on the parent first (`cli_test.go:144-149`), so the probe directory exists.
  - The script reads `touch '<stem>.left'` then `exec 'lym' beam dobby '<prime>'`. The pane runs `( setsid sh '<stem>.sh' > /dev/null 2>&1 & while …; done )`, and the `&` binds only to the `setsid …` command, so the loop runs in the foreground.
  - Without job control the background job stays in the pane shell's process group and does not lead it, so `setsid(1)` calls `setsid()` directly and then execs `sh`. `touch` therefore runs only after the session change.
  - If `setsid(1)` does fork, its parent exits harmlessly and the child calls `setsid()` before exec, so the mark still follows the session change.
  - The pane exits only after the mark exists, so the hangup cannot reach the child. Correct.
- **`detachFromPane`, the script never marks** (sh fails to start, or `touch` is refused).
  - The pane's loop has no bound of its own, but `pane` waits through `eventually` with `areaWait` = 90 s (`area_test.go:44`, `159-163`, `236-246`).
  - The test then fails with `waited 1m30s for the pane command setsid sh '…detachedN.sh' …`, which names the helper's script. This is a clear failure, not a hang until the package timeout.
  - If `touch` fails, the script still runs `exec` (no `set -e`), so the command runs and only the pane times out. No state is left inconsistent beyond the old code's.
  - Correct.
- **`detachFromPane`, process identity after `exec`.**
  - The pid that `one(t, "beam dobby", prime)` finds (`area_test.go:276-284`) is now the same pid, first as `sh <stem>.sh` and then as `lym beam dobby <prime>`.
  - Neither the script's command line nor the pane's (`sh paneN.sh`) contains "beam dobby", so `one` sees exactly one match.
  - `one` polls, so the extra exec hop changes nothing in what it reads. Correct.
- **Output and exit status at the call sites.**
  - The scripts behind the reboot (`966-972`), fill (`1099-1101`) and survivor (`1368-1370`) call sites write their own `.out`, `.status` and `.answers` files through absolute paths. Under `exec sh '<script>'` they run unchanged.
  - The `/dev/null` redirect still covers stdout and stderr, now inherited through the wrapper script.
  - Every call site discards the pane's exit code, which is now the loop's 0 where it was the background start's 0. Correct.
- **Stem uniqueness per rig** (`r.detached` plus `r.hub.Path`).
  - `rig` counts across its subtests in its own hub.
  - `second` (`1336-1340`) starts at 0 but writes under `rig.other.hub.Path`, a different directory, and that directory is created by `writeFile`. No collision. Correct.
- **The five changed call sites (dobby twice, reboot, fill, survivor).**
  - Each keeps its old command and quoting. The `> /dev/null 2>&1` moved from the command to the `setsid sh` wrapper, so the effect is the same. Correct.

**Findings:** none.

**Tool calls:**
- One grep of `func one` and `func running` in `area_test.go`, to check that the dobby lookup polls by command line and cannot match the wrapper script or the pane. The manifest did not cover those helpers.

I created no throwaway repositories.
