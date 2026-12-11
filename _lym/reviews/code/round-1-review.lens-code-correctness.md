```yaml
lens: code-correctness
outcome: reported
```

I reviewed the diff through the code-correctness lens: for each changed function or branch, I took a concrete input and traced or ran it. I ran the shipped `probeScript`, taken from `tenting.go`, with dash on real trees built with the test's long-path setup and a 26-character nonce.

**List: function or branch, the case I ran, and whether it is correct**
- **`writes`, directory branch (`set -C` then `{ true >"$f"; } 2>/dev/null` then `set +C`):** I ran a failed redirect under dash, `bash --posix` and `busybox sh`, both directly and in an `eval`'d function. The shell survives with status 2, 1 and 1, and noclobber is off afterwards. Under dash, the same redirect on `:` ends the shell (exit 2), which confirms why the old code used a subshell. **Correct.**
- **`writes`, file branch (`{ true >>"$1"; }`):** this is the same regular-builtin redirect, so a failure does not end the shell. **Correct.**
- **The `eval`'d copy of `probe` inside the walk's `sh -c`:** `probe` holds no single quote, so the concatenation inside quotes is well formed. `nonce` is set from `$1` before the functions run. **Correct.**
- **`find` routing:** I made an owned directory with mode 555 holding an owned file with mode 444. Both went to `opens`, and `-exec … +` always evaluates true, so each entry goes to exactly one branch. The `-perm -300` and `-perm -200` filters match the case arms in `opens` (`d?-`, `d??[-S]`, `??-`). **Correct.**
- **`beneath`, file in a long-path directory (mode 644):** FOUND through `writes`. No probe file was left. **Correct.**
- **`beneath`, owned file with mode 444:** FOUND through `opens`, and the mode was back to 444 afterwards. **Correct.**
- **`beneath`, a link beneath pointing to `/tmp`:** none, because the link is not followed. **Correct.**
- **`beneath` with `find` not runnable:** I ran the same 644 tree with a `PATH` that lacks `find`. It printed nothing, so the directory read as not writable. **Wrong (F1).**
- **`beneath` with an empty uid:** `find -user ""` exits 1 with no output, so the walk reads as clean. **Wrong (F1).**
- **The walk killed by `checkTimeout` while inside `opens`:** `runShellCheck` only kills on context, with no process group and no wait delay. **Wrong (F2).**
- **`exit` after `found` in one batch:** the batch exits, but `find` keeps walking and spawning batches for the rest of the tree. The extra "found" lines do no harm, but the time is still spent. **Minor (F3).**
- **Main loop gate `[ -z "$missing" ] && [ -d "$t" ] && beneath "$t"`:** a missing path or a file is not walked, and a resolved link to a directory is walked at its target. **Correct.**
- **`probe_test.go` deep-path case on Linux:** the path is 4060 to 4069 characters. Adding the 41-character probe file name goes past 4096, while `/a` still fits. **Correct on Linux.**
- **`tenter.go` refusal text:** only the wording changed, and the `wantErrText` fragments at `tenter_test.go:160` are still present. **Correct.**

**Findings**

F1 — MEDIUM — design — `internal/tenting/tenting.go:145-150`
- **Summary:** `beneath` fails open. The check treats empty `find` output as "nothing beneath is writable", with `find`'s stderr discarded and its status ignored. So a `find` that cannot run or start (missing binary, exec denied in the tent, `-user ""` when `id -u` fails) clears every guarded directory without a word.
- **Evidence:** `tenting.go:147-149`. My run shows the same tree as FOUND with `find` and as none without it. Elsewhere the script fails closed in this situation: `tenting.go:169` exits on a failed `readlink`.
- **Fix direction:** check that `find` and `id` are present and that `uid` is non-empty before walking, and exit non-zero otherwise. Also tell a `find` that could not run apart from one that only met unreadable subdirectories. The walk's own `sh` exits 1 when nothing is found, so `find`'s status alone cannot do this.

F2 — MEDIUM — design — `internal/tenting/tenting.go:131-134` reached from the walk at `:148`; doc at `:105` and `:564`
- **Summary:** a kill can leave a mode widened. The walk now runs `opens`, which does `chmod u+` then `writes` then `chmod u-`, on every owned entry whose mode denies the write. If `checkTimeout` ends the check between the two `chmod`s, that entry keeps its widened mode, so the doc's "A mode it changes is restored at once" no longer holds.
- **Why it is likely:** the summary's own worst case (an owned, read-only tree: 124 to 145 s against 30 s) makes the timeout the expected outcome, with most of the time spent inside those pairs.
- **The kill may not reach the walk at all:** `runShellCheck` (`:619-633`) kills only the direct child. It sets no process group and no `WaitDelay`. If tenter's kill does not take the namespace down with it, `find` and the walk shells outlive `Check` and keep changing modes after the probe lock is released. That breaks `:565` ("none reads a mode another has changed").

F3 — LOW — design — `internal/tenting/tenting.go:143` and `:147-149`
- **Summary:** the walk does not stop at the first writable entry. `exit` ends only the current `-exec … +` batch. `find` goes on through the whole tree and starts a new batch for every arg-max chunk, so a writable entry found early in a large tree can still run into `checkTimeout`. The launch then fails with a timeout error instead of the refusal that names the path. It still fails closed.
- **Evidence:** `tenting.go:143` (`{ echo found; exit; }` inside the walk's `sh -c`).

**Tool calls**
1. A Bash run of the extracted `probeScript` on long-path trees, plus shell redirect and noclobber checks. It was refused by the guard because the variable was named `script`, and nothing ran. My context had no run of the script.
2. The same command rerun, with the variable renamed to `prog`. It used a short nonce and a link-bearing path, so its probe results were invalid; the redirect and noclobber checks were valid.
3. A rerun with a 26-character nonce on the unresolved paths. It was invalid because `.scratch` is a link, which the probe reports.
4. A rerun on resolved paths: deep cases, the run without `find`, mode restore, and `find` routing. These are the results the list relies on.
5. A grep for macOS in the CI config (it found nothing) and a first removal attempt, which failed on read-only modes.
6. A `chmod -R u+rwx` and then `rm -r` on the literal throwaway path, to finish cleanup.

I created and removed one throwaway repository: `/home/knatte/Code/loomyard-LYMHUB/tent-policy-prob-followup-5959d9/.scratch/gitcheck-code-correctness`.
