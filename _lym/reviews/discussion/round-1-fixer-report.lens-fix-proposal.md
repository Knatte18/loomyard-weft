```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged each proposal the fixer carried out as proposed, looking for a concrete case where it is wrong.

**[BLOCKING] F1: `lym area stop` now kills whatever pids agent-written records name**
- Changed text: D3's stop bullet, "ends the processes the hub's `runproc` records under the host lym temp root name, which no area process writes". D3's start bullet also refuses on "a live process in the hub's `runproc` records".
- Problem: the `runproc` records do not live under the host lym temp root. They live in the hub, where agents write.
- Evidence: `internal/fabriclayout/hubpaths.go:141` says `RunProcDir(hub)` is `runproc` in the Bolt checkout's `.lym`, which is under the hub root. Callers pass that directory to `runproc.Register` in `internal/beamcli/dobbydeps.go:216`, `internal/kwinplace/child.go:98` and `internal/fabricengine/spawn.go:66`. D6 grants the hub root every right but `RESOLVE_UNIX`.
- Concrete case: an agent writes a record naming a live host pid, such as the operator's editor or another hub's daemon.
  - `lym area start` then refuses on every run.
  - Its way forward, `lym area stop`, ends that host process through `runproc`'s end verbs.
- This undoes the rule in the same bullet, "signalling only a pid whose cgroup is a scope of the area, whatever the run records name", which exists to stop exactly this.
- Outside the area's scopes, the start check and stop need a source no agent writes: the host tmux socket, the `daemon.lock` holder, or `runproc` records checked against a host-only fact.

**[MEDIUM] F10: the `legacy_tiocsti` refusal rests on a false premise and refuses kernels with the upstream default**
- Changed text: D3, "refuses, naming it, when `/proc/sys/dev/tty/legacy_tiocsti` reads 1, since an area process could then type into a host shell through `TIOCSTI`". The new Constraint adds "so `TIOCSTI` on a terminal that is not the caller's controlling one fails".
- Problem 1: even with legacy `TIOCSTI` on, the kernel accepts it only on the caller's controlling terminal unless the caller has `CAP_SYS_ADMIN`. That is the `current->signal->tty != tty` check in `tiocsti()`, `drivers/tty/tty_io.c`.
  - A host shell's pty is already the controlling terminal of the shell's session, so an area process cannot take it over without that capability.
  - So the sysctl does not decide whether an area process can type into a host shell.
- Problem 2: `/usr/src/linux-headers-7.0.0-31/drivers/tty/Kconfig:147-149` shows `config LEGACY_TIOCSTI` with `default y`. Any kernel built with the upstream default would have its area refused for no gain.
- Problem 3: the Constraint's wording describes legacy-mode behaviour, not what `0` does. With `0`, `TIOCSTI` fails for every caller without `CAP_SYS_ADMIN`, even on its own terminal.

**[MEDIUM] F11: the bound overstates what the operator sees on the first deploy**
- Changed text: D13's bound, "runs only after the operator has seen the commits and diff stat since the last deploy and confirmed". The `deploy` bullet says "or the pending commit's own diff stat when none is recorded".
- Concrete case:
  - Stage 1's hand deploys (D14 step 4) record no last-deployed commit.
  - So the first `lym area deploy` in Stage 2 shows one commit's diff stat.
  - It then runs a tree that holds every commit agents pushed since the last hand deploy.
- The bound does not hold for that run. The hand route of D14 also never writes the record.

**[LOW] F17: one refusal now covers two different cases, and one of them gets a way forward that never completes**
- Changed text: D13 `deploy`, "refuses a commit not yet on the fetched branch, naming the way forward: wait for the landing's push, then run `lym area deploy` again".
- Concrete case: an agent records through the verb a pending deploy of a commit that is not on `deploy_branch`, such as a side-branch commit. Every run then tells the operator to wait for a push that never lands, and the pending record has no way to be cleared.
- Before this change, a commit not on the branch was refused outright.

Checked with no finding:
- F9: `internal/gitkit/hermetic.go:105-134` rewrites the `GIT_CONFIG_COUNT` list and drops only `protocol.*` entries, so the credential entries survive.
- F2, F3, F4, F5, F6, F8, F12, F13, F15, F16, F18: no breaking case found.

Tool calls:
1. One Bash call that grepped for `GIT_CONFIG_COUNT` setters, located the `runproc` record directory's callers and read the `LEGACY_TIOCSTI` Kconfig in the installed headers. My context held none of the three.
2. Grep for a `runproc` directory helper. My context lacked where the records are stored.
3. Read of `internal/runproc/record.go:140-160` and its `dir` uses. Needed to see who supplies the directory.
4. Grep for `runproc.Register` and `runproc.Owners` callers. Needed to find the directory callers pass.
5. Read of `internal/fabriclayout/hubpaths.go:130-150`. Confirmed that `RunProcDir` is under the hub.
