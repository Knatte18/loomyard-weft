```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff changes in `internal/tenting/writeprobe.go` and in the test, and ran the new script in a throwaway repository to check.

**Cases run:**
- **`beneath`: which group each entry lands in, and in what order.** I compared the four `-perm` groups against the old `ls -ldL` patterns case by case:
  - a file without owner w goes to `w`;
  - a directory without w and without x (or with setuid but no x, the `S` case) goes to `wx`;
  - a directory without w but with x goes to `w`;
  - a directory with w but without x goes to `x`;
  - everything else, including entries another user owns, goes to `''`.

  find stops at the first group that matches, and `-exec … +` always counts as a match. The groups match the old `! -perm -300` set exactly. Correct.
- **`beneath`: hard links and batches run while find is still walking.** GNU find runs each `-exec … {} +` batch to the end before it continues, and the batch restores its modes before it ends. So find never reads a mode another batch has changed. Two names of one inode in the same batch get a change that does the same thing twice, and the restore takes it back. Run: 700 read-only files, each with a second hard-linked name, plus directories of modes 500, 400 and 600, with a 26-character nonce. Afterwards all 1400 names were still 444 and the directories kept 500, 400 and 600. The guarded path was reported and no probe file was left behind. Correct.
- **`walk`, empty `bits` (the `''` group):** no chmod runs, and each entry gets one `writes`. Correct.
- **`walk` with bits, where an entry already opens without the change:** the old script found it before any chmod. The new one adds the bit first, and the verdict is the same either way. Correct.
- **`walk`, `chmod u+` fails for part or all of a batch** (an entry gone, a read-only mount, or no chmod in the tent): the error is hidden, `writes` still runs, and a read-only entry still fails. The old script returned not-writable here, so the verdict is the same. The restore then runs `u-` on entries that lacked the bit anyway, which changes nothing. Correct.
- **`walk`, stopping at the first writable entry:** `break`, then the restore over the whole batch, then `echo found`. The old script restored the one entry and then exited, and the output is the same non-empty capture. Correct.
- **`walk`, a batch with no entries:** find never starts one for `{} +`. Correct.
- **`walk`, argument length of the chmod call:** chmod gets fewer arguments than the `sh -c "$walk"` exec that find already sized, because the script text drops out. In my run, paths of about 4 KB made 49 batches of roughly 40 entries each; no exec failed. Paths in a real object store are short, so batches are much larger. Correct.
- **`walk`, an entry whose name starts with `-`:** every entry starts with the absolute path `$t`. Correct.
- **Top-level `opens`:** unchanged. Correct.
- **Check killed in the middle of a batch:** see the finding below.
- **`TestConfinement_CheckStartsNoProcessPerReadOnlyEntry`:**
  - Each entry sits at 4073 bytes or less, so chmod succeeds. The probe file's name, with its 26-character nonce, pushes the path past `PATH_MAX`, so no entry ever opens and every one is tested.
  - The new script starts 1 `ls` and 2 `chmod` runs for both 1 and 16 entries.
  - The old script starts 4 and 49 runs, so this test would fail on it.

  Correct.
- **`makeDeepDir`:** builds the same path as the closure it replaces, and the callers rebuild the file path from `dir` and `"a"`. Correct.

**Finding:**

- **Severity:** LOW
- **Class:** design
- **Location:** `internal/tenting/writeprobe.go:379-383` (the `walk` add/restore pair)
- **Summary:** if a check is killed between the batch's `chmod u+` and `chmod u-`, owner bits can stay added on a whole batch of guarded entries. That can be over a thousand loose objects when paths are short; the old script could leave at most one. The killer can be `runCheck`'s `checkTimeout` kill or the capture child being ended. The window is also longer than before: the bits stay added for all of the batch's opens, not for one. The doc comments (`writeprobe.go:28-29` and `tenting.go:721-722`) say a mode can stay changed but not how many entries it can now affect. No verdict changes. The added bit only matters until the next check, which counts the entry as writable whatever its mode.
- **Evidence:** `.lym/burler/review-853353451/diff/001-internal-tenting.diff`, lines 379-383 and 299-300.

I found no other defect: the verdicts and the restored modes match the old script for every case above.

Tool calls (the first `strace` run was refused by a guard and ran nothing; it is not counted):
1. Made a throwaway repository and ran the extracted `probeScript` under `strace` on hard-linked read-only files and on the three directory groups. It printed only the guarded path, because the nonce was too short to keep the top directory closed. My context had no run of the new script.
2. Listed modes and the probes left behind. This first listing was wrong, and it showed no find ran beneath the directory.
3. Ran it again with a 26-character nonce: modes all restored, 49 batches, 98 chmod runs, one `ls`. This was the measurement needed to check modes and batch sizes.
4. `rm -r .scratch/gitcheck-code-correctness`: removed the throwaway repository I created at `.scratch/gitcheck-code-correctness`.
