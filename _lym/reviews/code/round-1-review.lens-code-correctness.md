```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced every function and branch the diff adds or changes, each with a concrete input.

**Cases run**

- `keepForward`
  - Twenty sessions in a row that never hold: `failed` reaches `forwardAttempts`, and it returns a give-up cause naming the count, the destination and the last cause. The wait goes 1s, 2s, 4s, 8s, 16s, then stays at 30s. Correct.
  - A session that held, then ended: `wait`, `failed` and `warned` reset, it logs one Warn, and the next session starts after 1s. Correct.
  - Context cancelled during a session or during the wait: returns "" and records nothing. Correct.
- `runForward`
  - Ready line printed: sets `held` and records Up with Since. Correct.
  - `cmd.Start` fails because ssh is missing: returns false with a cause, counted as a failed attempt. Correct.
  - A stdout line longer than the scanner's bound: the scanner stops, `io.Copy` drains the rest, then Wait runs. Correct.
  - Wait gets no `WaitDelay`: see finding 1.
- `forwardCause`
  - Nil error (an ssh killed by the context): "it exited". Correct.
  - Empty stderr tail: no ": " suffix. Correct.
- `setForward`, `giveUpForward`, `drainingWithForward`
  - `record.Forward` is non-nil whenever a Forward is set. The edit goes through the pointer, and Since is zero while the forward does not hold. Correct.
  - Nil `draining` plus a give-up: `drainWhen` drains within at most 8s. Correct.
  - Lock use: `mu` is never held across the call to `draining()`. Correct.
- `tailWriter`: writes larger than `limit` keep the tail. It is read only after Wait, and Wait waits for exec's stderr copy goroutine. Correct.
- `Run`
  - Forward set, bind fails: the record keeps Forward plus BindCause, and no session starts. Correct.
  - Shutdown order: `stop()` runs before `serving.Wait()` (defer order), so the context kills ssh before the wait. Correct.
- `State.DownReason`
  - Forward up with no farm: "no farm is connected". Correct.
  - Forward not up, empty cause: "holds no forward yet". Correct.
  - A cause with Draining set: Draining wins, as the case order intends. Correct.
- `ListenRefusal` / `ListenerDrain`
  - Transport ssh with `SSH == ""`: ForwardUnset, after ListenSet is checked. Correct.
  - Turning the forward on or off, or moving it: `DrainForwardMoved`. Correct.
- `listenerDrainCause`: the bound forward is taken from the config read at start, so switching direct→ssh drains with the transport/ssh cause. Correct.
- `farmForwardCommand`
  - `0.0.0.0:P`, `[::]:P` and `:P` give `127.0.0.1:P:127.0.0.1:P`. Go's `[::]` listener is dual-stack, so the IPv4 loopback reaches it. Correct.
  - `[fd00::2]:P` gives a bracketed target, which OpenSSH's `-R` parser accepts. Correct.
  - Readiness: sshd answers the tcpip-forward global request before it opens the session channel. With `ExitOnForwardFailure`, a refused bind therefore exits before the ready line. Correct.
- `farmCandidates` under ssh: one candidate, `127.0.0.1:&lt;listen port&gt;`, the same port the `-R` binds. farmserve does not filter loopback candidates. Correct.
- `awaitFarmForward`
  - Listener not live: immediate error.
  - Destination mismatch (a live direct listener after a switch to ssh): immediate error saying it drains. The old listener drains on the config change, and a later start restarts it. Correct.
  - Up false past the 20s bound: error carrying DownReason. Correct.
  - SSH empty under ssh: never reached, since `runFarmStart` and `runFarmPair` refuse an empty `gate.farm.ssh` and the listener refuses ForwardUnset. So `record.Forward` is non-nil whenever the Up branch runs. Correct.
- `startFarmOverSSH`
  - Under ssh it waits for the forward before handing the pairing. Correct.
  - A connected farm with enough slots returns before the wait. Correct.
- `startFarmListener`: a live listener whose forward differs from the config is ended or waited out; one whose forward matches is kept. Correct.
- `runFarmPair` / `pickListenAddress`
  - Empty written address under ssh: binds `127.0.0.1:0` and writes the loopback address. Correct.
  - Written `0.0.0.0:P` kept under ssh (wildcard host). The forward reaches it at the loopback. Correct.
  - The way forward of unsetting `gate.farm.listen` then pairing: the old listener drains on the empty address (ListenMoved), and pair picks a new loopback port. Correct.
- `renderFarmSetupScript` (step 5) under `set -e`
  - `authorized_keys` absent: grep exits 2, `|| true` absorbs it, and the new file holds one line. Correct.
  - File holds only the key's line: grep -v exits 1, `|| true` absorbs it, and the line is replaced. Correct.
  - Other keys present: kept. Correct.
  - A duplicate key across hubs: collapses to one line. Correct.
  - `sshPublicKey` takes the key's fields from the .pub file (`strings.Fields`, `farmssh.go:188`), so a line an earlier setup wrote for the same key matches `-F`. Correct.
  - The `{alive}` and `{aliveinterval}` placeholders: `{alive}` cannot match inside `{aliveinterval}`. Correct.
  - `chown` and `chmod 600` still run after the `mv`. Correct.
- `decodeConfig`
  - An explicit `transport: ""` or `tunnel`: refused with the key named in full. Correct.
  - No transport key: the template's `direct` fills it, which `templateDefaults` holds. Correct.
- `farmStatusOf`: forward shown only when the listener is live; cause omitted when empty. Correct.

**Findings**

1. **LOW · design** · `internal/farmlisten/forward.go:158-189` (`runForward`)
   - **Summary:** `cmd.WaitDelay` is never set. A process that ssh starts can inherit and hold the stderr pipe, such as a ProxyCommand from the user's ssh config, which a managed laptop may carry. Then `cmd.Wait`, and with it `Run`'s deferred `serving.Wait()`, blocks after the context kills ssh until that process exits. The listener's stop or drain is held up by up to sshd's keepalive bound or longer.
   - **Evidence:**
     - `forward.go:169-170`: `cmd.Stderr` is a non-`*os.File` writer, so exec copies stderr through a goroutine that Wait waits for.
     - `forward.go:187`: `err = cmd.Wait()`, with no `WaitDelay` set.
     - `run.go:117-119`: `defer serving.Wait()` after `defer stop()`.

No other wrong result, swallowed error or inconsistent failure state was found in the changed code.

**Throwaway repositories:** I created none.

**Tool calls:**
- `grep farmserve/farmwire` for loopback filtering of candidates: my context had not shown whether the farm refuses a loopback candidate.
- `sed run.go:95-142`: the diff showed only hunks, and I needed the defer order of `stop` and `serving.Wait`.
- `grep sshPublicKey`: to see the format of the authorized key string, which decides whether the `grep -vF` match catches an earlier setup's line.
