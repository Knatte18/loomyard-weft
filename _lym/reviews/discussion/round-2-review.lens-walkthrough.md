```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens. I ran each decision's mechanism end to end, feeding each step the data the step before it actually produces.

**Walkthrough list**
- D1: deploy builds `lym` with `CGO_ENABLED=1`, then `lymfarm` with `CGO_ENABLED=0` beside it. Purpose met.
- D2: operator pastes the printed target into a new Windows shortcut. Purpose missed (F-W1).
- D3: listener on Neve changes LAN IP while the farm is connected; the farm redials using the candidates from the last connect. Met for an IP change; a port change needs a new pairing (D6 says so).
- D4: two concurrent gate calls on an opted-in hub start the listener once under the lock. Met.
- D5: reflected challenge. The proof is bound to a role, so it fails. Met.
- D6: pair on an empty machine key binds port 0, writes the port, then the listener binds it. Met.
- D7: a new commit on Neve is deployed. The stamped `lymfarm` hash changes, so the server swaps and drains. Met; the cost is one swap per deploy (F-W5).
- D8: fresh farm, caller go1.26.8 from `GOROOT=/usr/lib/go-1.26`. The toolchain is sent and the next run builds. Purpose missed (F-W2).
- D9: the snippet's `--probe` runs as root and creates the D11 namespaces. Purpose missed when its namespace step mounts `/proc` (F-W3).
- D10: a run with uid 1001. `TMPDIR` is `/srv/lf/abcd/tmp/lym-1001/rwxyz`, 32 characters. Met.
- D11: the runner clones with `CLONE_NEWNS`, mounts `/proc` and drops to the run user. Purpose missed (F-W3).
- D12: a farm `tier1` run whose package holds a `tier1` test but is built without its tag; the caller counts. Purpose (parity with local) missed (F-W4).
- D13: a module the farm lacks; the caller sends it from its cache. Met.
- D14: a grant reaching a request already cancelled is released at once. Met.
- D15: a PriorityOther call while 3 local slots are held and 2 Other waiters queue. Purpose missed (F-W6).
- D16: a `shared_build` tier stays local. Met.
- D17: a farm attempt leaves a stray file, then crashes the runner, then reruns locally. Met for the verdict; the stray is lost (F-W7).
- D18: a record without `Host` reads as the caller's machine. Met.
- D19, D20, D21: documents and notes only; nothing to run. Met.

**Findings**

**F-W1 — BLOCKING, design, `_lym/discussion/decision-record.md:55`**
- Summary: the target D2 prints cannot be pasted into a Windows shortcut. Its fixed parts alone are about 160 characters: `wsl -d Ubuntu -u root --`, the 64-hex token and the 64-hex SHA-256. The candidates, install directory and handshake version come on top, then the bash logic itself: probe, previous-binary fallback, a fetch loop over `/dev/tcp`, the `sha256sum` check, rename, exec with the pairing on stdin, and the wait-for-key path. That is far past the roughly 260-character limit of the shortcut dialog's Target field.
- D2 rests on this Windows fact without stating or pinning it, so the operator's "one command, once, from the shortcut" fails at its first step.
- Fix: measure the rendered target's length against the Target field's limit and record the result with its source. Then redesign so the shortcut's target fits, for example a short target plus a once-run setup command that writes the snippet, or a generated `.lnk` whose Arguments are set programmatically. Add the length to a D2 criterion.
- Evidence: decision-record.md:55-63.

**F-W2 — MEDIUM, design, `_lym/discussion/decision-record.md:154`**
- Summary: D8 sends "its own Go distribution (its `GOROOT`)", but Neve's `GOROOT` is Ubuntu's `golang-1.26-go` package. In it, `src`, `lib`, `api`, `misc` and `test` are relative symlinks to `../../share/go-1.26/`.
- Sent as a tree into `/var/lib/lym-farm-go/&lt;version&gt;`, those links dangle. The hello then reports go1.26.8 present, and every build on the farm fails for lack of the standard library's source. The failed builds come back as failed tiers, a false red.
- D8's rationale "a Go distribution is self-contained" is unpinned and false for this layout. The binaries are static (checked with `file`); the tree is not self-contained.
- Fix: state that the send dereferences `GOROOT`'s links (its resolved size is 264 MB against 77 MB unresolved), and record the `ls -la` evidence. Add the symlinked layout to the D8 tier1 criterion.
- Evidence: `ls -la /usr/lib/go-1.26/`, `dpkg -S`, `du -shL` output in context; decision-record.md:154, 166.

**F-W3 — BLOCKING, design, `_lym/discussion/decision-record.md:199-200`**
- Summary: the root path of D11 overmounts the farm's own `/proc`. The server starts the runner with `CLONE_NEWNS` as a clone flag, and the runner mounts a fresh `/proc`.
- Go marks `/` private (`MS_REC|MS_PRIVATE`) only for `Unshareflags`, not for `Cloneflags` (`$GOROOT/src/syscall/exec_linux.go:471-474`). Under systemd, the default on Ubuntu 24.04 in WSL, `/` and `/proc` are mounted `shared`, as on Neve (`findmnt`).
- So the run's `/proc` mount propagates to the server's namespace. The server and every later probe then see only that run's pids.
- The evidence D11 cites, `unshare -Urnpf --mount-proc`, makes mounts private by default, which hides this step. The non-root test mode creates the mount namespace inside a user namespace, where shared mounts are reduced to slave, so no tier1 criterion can see the fault. The `--probe` namespace check (D9) has the same exposure.
- Fix: state in D11 that the runner marks `/` recursively private before any mount. State in the Constraints that the non-root mode leaves this untested, and add a Review acceptance row for it.
- Evidence: decision-record.md:199-200, 352; `exec_linux.go:468-474`; `findmnt` output `shared`.

**F-W4 — MEDIUM, design, `_lym/discussion/decision-record.md:228-231`**
- Summary: D12 has the caller's counter build the record from the raw output. `runTierCommands` (internal/gatecli/tierrun.go:205-212) also runs `emptyTierFailure`, which reads `go.mod` and the `_test.go` files under `resolveRunDir(root, invocation.dir)` (tierrun.go:776-806).
- D12 rewrites each `dir` under the farm's `tree`. On the caller that path does not exist, so `modulePathOf` returns "" and the empty-tier check never fires for a farm run. A `tier1` package whose command lacks its tag passes on the farm and fails locally, against D12's parity criterion.
- `record.RunDir` (tierrun.go:217-219) would likewise name the farm's path.
- Fix: state in D12 which side runs `emptyTierFailure`. Either the caller runs it against its own invocation dirs, or the runner runs it and returns the line as a guard fact. State that `RunDir` keeps the caller's directory.
- Evidence: tierrun.go:205-219, 776-806.

**F-W5 — LOW, design, `_lym/discussion/decision-record.md:133`**
- Summary: the build id is the SHA-256 of `lymfarm`. The deploy step builds with the default `-buildvcs`, which embeds `vcs.revision`, so every commit that is deployed changes the id even when no farm code changed.
- Each deploy then forces a swap and a drain of up to the longest run's timeout, and the 10-minute limit marks the farm down for deploys closer together than that.
- Fix: state that `lymfarm` is built with `-buildvcs=false`, so its hash changes only with its code; the dirty-tree criterion still holds. Otherwise state the per-deploy cost as a Bound.
- Evidence: tools/deploy/main.go:89; decision-record.md:133-146.

**F-W6 — MEDIUM, design, `_lym/discussion/decision-record.md:279-280`**
- Summary: D15 counts locally "the pool's priority tickets of equal or higher priority", but `queueTicket` returns nil for `PriorityOther` (internal/gateslot/priority.go:73-77), so no Other waiter holds a ticket.
- Case: an Other call while 3 slots are held and 2 Other waiters queue. The chooser counts nobody ahead and picks local, while the farm would finish first. Other is the default priority (`SlotPriority`).
- Holders also carry `Tier` but no gate key (pool.go:74-93), so the per-gate-key median D15 claims for holders always falls back to the tier-wide figure.
- Fix: state that Other waiters also take a ticket, which outranks nobody because `outranked` skips ranks `&lt;= priority`. State that tickets and `Holder` gain the gate key.
- Evidence: priority.go:73-77, 110-125; pool.go:74-93.

**F-W7 — LOW, design, `_lym/discussion/decision-record.md:302-303`**
- Summary: today `retryTier` passes one listing to both attempts, so a file the first attempt left still fails the call (tierrun.go:88-91). After D17's farm→local rerun, the stray files the farm attempt reported in its result message are dropped. A crash-then-pass call never reports a test that wrote outside its temp directory.
- Fix: state that the stray files a farm attempt returned fail the tier even when its rerun passes.
- Evidence: tierrun.go:86-91; decision-record.md:238, 302-303.

**Tool calls**
None; my context already held everything these walkthroughs needed.
