```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked each bound and claim in `decision-record.md` and report the ones that break.

**Claims attacked**
- D2: one shortcut target, pasted once, carries the whole snippet. **Broken** (finding 1).
- D2: the snippet executes only a binary whose SHA-256 matches its pairing. Held.
- D2: an observer of the LAN never learns the token. Held: the bootstrap carries no token, and D5 sends no token on the wire.
- D2, D10: the lock keeps a second start from sweeping live runs. **Broken** across D7's re-exec (finding 6).
- D2: a changed address reaches the farm without a new pairing. **Broken** for a port change (finding 11).
- D5: a reflected challenge fails, and a frame cannot be injected. Held: the proof covers role and both challenges, and each frame MAC covers direction and sequence.
- D7: a swap holds grants for at most the longest active run. Held as stated. Its frequency is **broken** (finding 7).
- D7: the bound for two callers of different builds. Held: the record states the cost.
- D8: "a Go distribution is self-contained", so the caller sends its `GOROOT`. **Broken** on Neve (finding 4).
- D9: no swap, checked by a probe. Held at start only (finding 12).
- D10: `TMPDIR` is at most 32 characters. Held: `/srv/lf/abcd/tmp/lym-12345/rxxxx` is 32 characters.
- D11 Bound and Goal: "the code closes network reach beyond loopback" and nothing leaves WSL2. **Broken** (finding 2).
- D11: the runner mounts a fresh `/proc` in its own mount namespace, and the non-root test mode covers this. **Broken** (finding 3).
- D11: logs never hold paths of the tree. **Broken** (finding 8).
- D11: the run marker keeps a nested gate under the runner's guards. Held: pid 1 is the namespace's init and an ancestor of every command.
- Declared `PATTERN-gate-farm`: "a run stays in RAM". **Broken** (finding 13).
- D13: a module the caller cannot send costs one local run. **Broken** in shape (finding 10).
- D15: the local queue is read from priority tickets "of equal or higher priority". **Broken** (finding 5).
- D15: the detached front's cap per host. **Broken** in effect (finding 9).
- D17: the rerun is checked against a listing taken after the farm attempt, and nothing is lost. **Broken** for the farm attempt's stray files (finding 14).

**Findings**

1. **BLOCKING, design** — `_lym/discussion/decision-record.md:55`
   - Summary: the D2 shortcut target cannot hold the snippet D2 describes.
     Windows' shortcut Properties and Create Shortcut dialogs cap the Target field near 260 characters (MAX_PATH).
     The `wsl -d Ubuntu -u root --` prefix, a 64-hex token and a 64-hex digest already take about 155 of them.
     The snippet must also carry the handshake version, the install directory and the candidates, plus the logic of lines 56–63: probe, fall back to the previous binary, wait for a key, loop a `/dev/tcp` fetch over candidates, run `sha256sum`, rename, exec, and pipe the pairing to stdin.
     That logic alone runs to hundreds of characters.
     The record states no length and no pin, so the operator's "one command, once" path fails at the paste.
   - Evidence: `decision-record.md:53-63`, which lists what the target carries.
     The Windows limit is a documented shell limit, and the record cites nothing.
   - Fix: measure the rendered target against the limit and pin it.
     Then keep the target short (for example, a fixed short loader plus compactly encoded pairing data), or make the one command something that creates the shortcut programmatically, where the arguments field is longer.

2. **BLOCKING, design** — `_lym/discussion/decision-record.md:217`
   - Summary: D11's Bound says "the code closes network reach beyond loopback", but the network namespace does not cover filesystem unix sockets, and the run's mount namespace is a copy of the server's.
     A run, as the run user, can still connect to:
     - WSLg's `/mnt/wslg/.X11-unix/X0` and `/tmp/.X11-unix`, which are world-writable; WSLg's clipboard syncs with Windows.
     - `/mnt/wslg/PulseServer`.
     - WSL init's `/run/WSL/*_interop`, which D9:173 leaves unprobed as "unverified".
     Each one reaches the Windows side, against the Goal (line 9) and the board's "no Windows program started from a run".
     D19 does not set `guiApplications=false`, and no D9 probe checks `/mnt/wslg`.
   - Evidence: `decision-record.md:9`, `:173`, `:199-200`, `:217`, `:321`.
   - Fix: in the runner's mount namespace, mount empty tmpfs over `/mnt/wslg`, `/tmp/.X11-unix` and `/run/WSL`, or bind the run's root to the RAM root alone.
     Add `guiApplications=false` to D19 and a `/mnt/wslg` probe to D9.
     Add a tier1 row: a run cannot connect to a unix socket outside its run directory.

3. **MEDIUM, design** — `_lym/discussion/decision-record.md:199`
   - Summary: D11 starts the runner with `CLONE_NEWNS` in its clone flags, and the runner mounts a fresh `/proc`.
     Go marks `/` `MS_REC|MS_PRIVATE` only for `Unshareflags`, never for `Cloneflags`.
     On a systemd host, `/` and `/proc` are shared (`findmnt` on Neve prints `shared` for both).
     So the runner's `/proc` mount propagates to the host and overmounts the server's `/proc`.
     The Constraint's evidence (line 352) runs `unshare(1)`, which makes mounts private by default, so it hides the step.
     The non-root test mode creates the mount namespace inside a user namespace, where shared mounts become slave, so no tier1 test sees the root path's behaviour.
   - Evidence: Go `src/syscall/exec_linux.go:468-474`; `findmnt` output (`shared`, `shared`); `decision-record.md:199-200`, `:352`.
   - Fix: state in D11 that the runner marks `/` recursively private before any mount, and pin it.
     Add the step to the review criteria at line 394, or give it a seam.

4. **MEDIUM, design** — `_lym/discussion/decision-record.md:154`
   - Summary: D8 has the caller send "its `GOROOT`" on the grounds that "a Go distribution is self-contained" (line 166).
     Neve's `GOROOT` is Ubuntu's `golang-1.26-go` at `/usr/lib/go-1.26`, whose `src`, `lib`, `api`, `misc` and `test` are relative symlinks into `../../share/go-1.26/`.
     It is 77 MB without following links and 264 MB with them.
     A plain send leaves the farm with dangling links and no standard library source.
     Its `go.env` also sets `GOTOOLCHAIN=auto` and `GOPROXY=https://proxy.golang.org,direct`.
     These matter for any process that runs without the runner's overrides, such as the D13 `go mod download` side.
   - Evidence: `ls -la /usr/lib/go-1.26`, `du -shL`, `dpkg -S` and `go.env` output, all read this session.
   - Fix: in D8, send the dereferenced tree, and record the static-binary check (`file` printed "statically linked" for `go`, `compile`, `link`, `cgo` and `vet`) and the symlink layout as evidence.

5. **MEDIUM, design** — `_lym/discussion/decision-record.md:279`
   - Summary: D15 reads the local queue from the pool's priority tickets "of equal or higher priority".
     `queueTicket` gives a `PriorityOther` waiter no ticket, and `PriorityOther` is every call outside the card, batch and lock-holder keys.
     So for the most common priority, no equal-priority waiter is ever seen: the local wait is underestimated and calls go local.
     `Holder` also carries `Tier` but no gate key, so a holder's per-gate-key median cannot be looked up.
   - Evidence: `internal/gateslot/priority.go:73-77`, `:39-49`; `internal/gateslot/pool.go:74-93`.
   - Fix: state that every waiter, `PriorityOther` included, takes a ticket carrying tier and gate key, and that `Holder` gains the gate key.
     `outranked` skips ranks less than or equal to its own, so an `Other` ticket outranks nobody.

6. **LOW, design** — `_lym/discussion/decision-record.md:138`
   - Summary: D7 re-execs the server, but Go opens files close-on-exec, so the D2 lock (line 64) drops at the exec until the new image takes it again.
     A shortcut start in that window takes the lock and runs with only its own pairing.
     The re-exec'd server then finds the lock held and hands over "its pairing", singular in D2:65–66, not every pairing it kept.
   - Evidence: `decision-record.md:64-66`, `:138`.
   - Fix: keep the lock fd across the exec (clear `FD_CLOEXEC`), or have the handoff carry every pairing.

7. **LOW, design** — `_lym/discussion/decision-record.md:133`
   - Summary: the build id is the `lymfarm` binary's SHA-256, and the install step builds with the default `-buildvcs`.
     The binary then embeds `vcs.revision`, so every commit's deploy changes the id even when no farm code changed.
     Each such deploy forces a swap, holding all grants for up to the 30-minute `timeout_min`.
     A second deploy within 10 minutes leaves the farm down (line 144).
   - Evidence: `tools/deploy/main.go:90`; hub `gate.yaml` `timeout_min: 30`; `decision-record.md:133-144`.
   - Fix: state the expected swap rate as a bound, or build `lymfarm` without a VCS stamp so its hash follows its code.

8. **LOW, consistency** — `_lym/discussion/decision-record.md:208`
   - Summary: D11 says the logs never carry paths of the tree, yet it changes only the command spawn line (line 209).
     The prebuild code that moves into `internal/gaterun` logs `-C &lt;tree root&gt;` and `-o &lt;bin&gt;`.
   - Evidence: `internal/gatecli/prebuild.go:119`.
   - Fix: name every attempt-code log line that carries a path, or state that runner mode drops path attributes.

9. **LOW, design** — `_lym/discussion/decision-record.md:285`
   - Summary: under D15's rule, a call that ran tier0 on the farm and tier1 locally counts toward neither host.
     When the chooser routinely splits a call's tiers, `longWait` finds fewer than `longWaitMinCalls` full calls, and the long cap never applies.
   - Evidence: `internal/gatecli/detachfront.go:492`, `:525-527`.
   - Fix: weigh a mixed call by its whole wall time, or state the lost long cap as a bound.

10. **LOW, design** — `_lym/discussion/decision-record.md:251`
    - Summary: D13 sends the modules "its `go.sum` names".
      `go.sum` also lists `/go.mod`-only and unselected versions the build never needs.
      If one of them cannot be downloaded, every farm attempt becomes a pre-run failure and runs locally, even though the local build never needed that module.
    - Evidence: `decision-record.md:251-253`.
    - Fix: send what the build list needs (`.mod` files for the graph, zips for the modules whose packages are built), not every `go.sum` line.

11. **LOW, consistency** — `_lym/discussion/decision-record.md:68`
    - Summary: D2 says a changed address reaches the farm without a new pairing.
      Under D6:123, a port change makes pair print a new target, which the operator must paste into the shortcut again.
      The D3 criterion (line 377), "another port named in the last connect's candidates", describes a case D6 never produces.
    - Evidence: `decision-record.md:68`, `:123`, `:377`.
    - Fix: state that a port change needs a re-paste of the shortcut, and correct the D3 criterion.

12. **LOW, design** — `_lym/discussion/decision-record.md:172`
    - Summary: the swap, interop and drive-mount probes run only at server start.
      A `swapon` or a mount made later goes unseen while the server keeps granting runs.
    - Evidence: `decision-record.md:171-174`.
    - Fix: rerun the probes before each grant, or state the bound.

13. **LOW, consistency** — `_lym/discussion/decision-record.md:403`
    - Summary: the declared `PATTERN-gate-farm` text says "a run stays in RAM", but only environment redirection enforces it.
      The run's mount namespace keeps `/tmp`, `/var/tmp` and the WSL2 disk writable to the run user, so a hard-coded path writes outside RAM.
    - Evidence: `decision-record.md:199-203`, `:403`.
    - Fix: mount tmpfs over the writable shared paths in the run's mount namespace, or narrow the PATTERN text.

14. **LOW, design** — `_lym/discussion/decision-record.md:303`
    - Summary: today `retryTier` passes one listing to both attempts, so a file the first attempt left still fails the call.
      Under D17, stray files a crashed farm attempt reports are dropped: the local rerun takes a fresh listing, and no rule carries the farm's stray list forward.
    - Evidence: `internal/gatecli/tierrun.go:88-91`; `decision-record.md:303`.
    - Fix: state that a farm attempt's reported stray files fail the call even when the tier reruns locally.

No tool calls made.
