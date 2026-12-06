```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each branch the diff adds or changes in `startScriptRun`, `pruneFarmServers` and the prune call in `startFarmOverSSH`.

**Per function or branch: the case I ran, and whether it is correct**

- **`probe`**
  - Case: a probe that exits 0 and prints the version returns 0.
  - Case: a probe that exits 0 and prints another version returns 1.
  - Case: a probe that exits with `machine_exit` returns 2; any other exit returns 1.
  - `$?` is read after a `local` declared on its own line, so it holds the substitution's status. Correct.
- **`probe_or_stop`**
  - Case: the installed server's probe returns 2. The script stops with `machine_exit` and names `$1`; this matches the old behaviour.
  - Case: the probe returns 1, so the loop goes on to the previous server.
  - The later fetch also goes through it, so the old stop on a machine failure holds there. Correct.
- **`fetch`**
  - Case: no candidate answers. Each `$partial` is removed and cleared, and the function returns 1.
  - Case: the digest does not match. The file is removed and the next candidate is tried.
  - Case: `mktemp` fails. `stop` runs with `partial` empty.
  - Its `local fetched` keeps the global `fetched` flag intact. Correct.
- **`unlocked`**
  - Case: a server holds the flock (gofrs flock is flock(2), the same lock the `flock` command takes). `flock -n` fails, nothing runs, and fd 9 is closed.
  - Case: the lock is free. The command runs, fd 9 is closed and the status is returned.
  - fd 9 is closed before any `exec`, so it does not leak into the server. Correct.
  - The lock is released before the server is exec'd; see finding 3.
- **`install_fetched`**
  - Case: no installed server. The fetched file moves in.
  - Case: the first `mv` fails. It returns 1, the installed server stays, and `$partial` is then removed.
  - Case: the first `mv` succeeds and the second fails. `$server` is now missing, but the old build sits in `$previous`, and the loop tries `$previous` next, so the farm is never left with no server.
  - Correct.
- **Refused check**
  - Case: `update.json` lists the 64-digit digest, so `refused=1` and the fetch-first path is skipped.
  - The causes in that record carry 12-digit short ids only, so a cause cannot match the full digest by accident. Correct.
- **Fetch-first, installed build differs, lock free, fetch fails**
  - `tried=1`, `fetched` is empty, and the loop tries the installed and previous servers.
  - The later fetch is skipped, and the script ends with "no candidate answered".
  - No candidate is fetched twice and no `$partial` is left behind. Correct.
- **Fetch-first, fetched probe passes, install succeeds**
  - `partial=` is cleared and the server is exec'd with the pairing. Correct.
- **Fetch-first, fetched probe fails, installed server passes** — the installed server runs, and `$partial` is removed. Correct.
- **Fetch-first, fetched probe fails, no installed or previous server** — see finding 1 (wrong message and exit code).
- **Fetch-first, fetched probe passes, `unlocked install_fetched` refused because a server took the lock meanwhile**
  - The loop runs the installed server, which hands the pairing over.
  - If the installed server instead fails its probe for another cause, see finding 2 (wrong message).
- **Server running (lock held)**
  - `unlocked true` fails, so `tried` stays empty and the installed server is probed and exec'd, which hands the pairing over. Correct.
- **Installed build equals the hub's build**
  - The fetch-first path is skipped and the old order applies.
  - If that build fails its probe for another cause, the later fetch runs once and goes through `probe_or_stop`. Correct.
- **Refused build, installed server fails its probe for another cause, no previous server**
  - The later fetch installs the refused build, as the old script did. Correct, and unchanged.
- **`pruneFarmServers`**
  - Case: an empty `inUse`. Everything but `.keep-*` is removed.
  - Case: a remove fails. It is collected, and `errors.Join` of none is nil.
  - The directory exists, because `keepFarmServer` ran before it.
  - Names in `inUse` are SHA-256 hex, the same form as the kept files' names. Correct.
- **Prune call in `startFarmOverSSH`**
  - Case: `live` is false. `inUse` holds only the hub's digest.
  - Case: the prune fails. A warning is logged and the start goes on.
  - Correct as written; see finding 4 for a build that is still needed.

**Findings**

1. **LOW — design**
   - Location: `internal/gatecli/pair.go`, `startScriptRun`, the fetch-first `else` branch and the final `stop` lines.
   - Summary: with no installed or previous server, a fetched build whose probe fails on the machine prints "so an installed one starts instead", though none is installed. The script then ends with exit 1 and "neither … nor an installed one passes".
   - Before the change, this case stopped with `machine_exit` and "the machine failed a start probe of …; fix each cause named above". So the message misleads, and the cause class the exit code carried is lost.
   - Evidence: the diff hunk at `pair.go`, the lines with `probe "$partial"` then `echo "lymfarm: the farm server of SHA-256 $sha256 failed its start probe, so an installed one starts instead"`, then `[ -z "$fetched" ] || stop "neither …" 1`.
2. **LOW — design**
   - Location: `internal/gatecli/pair.go`, `startScriptRun`, the final `[ -z "$fetched" ] || stop` line.
   - Summary: when the fetched build passed its probe but `unlocked install_fetched` was refused or failed, and the installed server then fails its probe for another cause, the script blames a failed probe.
   - It says "neither the farm server of SHA-256 … nor an installed one passes its start probe". The real cause is that the fetched build could not be installed: the lock was taken or an `mv` failed.
   - Evidence: the diff hunk, the line `unlocked install_fetched &amp;&amp; exec "$server" …` falling through to `rm -f "$partial"`, and the final stop line.
3. **LOW — design**
   - Location: `internal/gatecli/pair.go`, `unlocked` and the fetch-first block.
   - Summary: the lock covers only the moves. It is released before `exec "$server"` and is not held across the fetch.
   - So a concurrent start of another hub can still replace the installed server in the gap before the newly exec'd server takes `lymfarm.lock`.
   - That breaks the invariant the `unlocked` comment states: "A running server starts its runners from the installed path, so the installed server is replaced only under the lock".
   - The window is narrow: two hubs' starts, with no server running.
   - Evidence: the diff lines for `unlocked`, which runs `exec 9&gt;&amp;-` before `return`, and the call site `unlocked install_fetched &amp;&amp; exec "$server" …`; `serveHeld` in `internal/farmserve/serve.go:214-217` takes the lock only after the server starts.
4. **LOW — design**
   - Location: `internal/gatecli/farmssh.go`, the prune call in `startFarmOverSSH`.
   - Summary: `inUse` holds only this start's digest and the builds of farms already connected. A build that an earlier start just sent to a farm, which is still fetching or probing and not yet connected, is removed.
   - Example: a start from another lym build of the same hub within the farm's fetch window. Then `serveBootstrap` finds no file and the farm's script ends with "no candidate answered".
   - The same holds while a restarted listener has not yet seen the farm reconnect.
   - Evidence: the `farmssh.go` diff, where `inUse` is built from `digest` plus `record.Farms`; `internal/farmlisten/bootstrap.go:71`, which opens `filepath.Join(h.opts.Binaries, digest)`.

No tool calls made; no throwaway repository created.
