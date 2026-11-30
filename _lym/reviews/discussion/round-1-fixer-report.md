---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposal took the hub's `runproc` records as a source of pids for the start refusal and for `lym area stop`. Those records lie in the hub (`internal/fabriclayout/hubpaths.go:141`), which agents write, so a forged record would make `lym area stop` end any host pid. A record-named pid now counts only when its `/proc/<pid>/exe` is the installed `lym` and its canonical cwd lies under the hub root. The tmux server is found by the host socket's `SO_PEERCRED` and the creel daemon as the holder of `daemon.lock`. `lym area stop` kills the host server last."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposal had a limit of 0 ask for a scope with no `MemoryMax`. That would take a gate run started from a pane out from under the pane's cap. The record keeps today's `RunScopedVia` behaviour instead: a limit of 0 asks for the memory limits of the caller's own cgroup (`runScopedPlatform`, `internal/proc/memorycap_linux.go:172-189`), with low CPU weight."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposal's `tier1` criterion runs the new binary from a pane, and a pane needs a tmux server, which is `tier2`. The criterion now runs it from a process under the area's ruleset, which `tier1` can hold. The rename install is confirmed at `tools/deploy/main.go:167-178`."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "Applied as written, the rule would refuse every start: D6's device grants lie under the read grant on `/dev`, and the hub's own creel socket directory lies under the creel root, which is a host-side input. Both are exempted by name."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The Constraint records the observed values (`legacy_tiocsti` reads 0, `CONFIG_LEGACY_TIOCSTI` unset on 7.0.0-31). The proposed refusal when the sysctl reads 1 was added and then removed after the self-check. `TIOCSTI` on a terminal that is not the caller's controlling one needs `CAP_SYS_ADMIN` whatever the sysctl says, so the sysctl decides nothing for the area. Upstream `LEGACY_TIOCSTI` defaults to y, so the refusal would have refused such kernels for no gain. The `TIOCGPTPEER` sentence is dropped from Open risks."
  - id: F11
    disposition: fixed-differently
    reason: "With no last deployed commit recorded, the proposal showed the pending commit's own diff stat. Then the first deploy after Stage 1's hand deploys would run commits the operator never saw. `lym area deploy` now refuses in that case and names `--since <commit>` to record the commit last deployed by hand."
  - id: F12
    disposition: fixed-differently
    reason: "The proposal granted the one release directory the link resolves into. The grant is the releases directory that holds it (`~/.codex/packages/standalone/releases/` on Neve), so a Codex update keeps working inside the area. `~/.codex` itself stays ungranted."
  - id: F13
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed-differently
    reason: "Waiting for the push, the proposal's only way forward, never completes for a pending commit that never reaches the branch, such as a commit an agent recorded or a rejected push. The refusal also names `lym area deploy --drop`, which clears the pending deploy."
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed-differently
    reason: "The tmux Constraint now cites the study and its section. The pidfd fact has no source readable here: the kernel source was not read, and Neve's `proc_pid_fdinfo(5)` and `pidfd_open(2)` do not document it. The Constraint says so, names `pidfd_show_fdinfo`, and leaves the existing D8 criterion for a sender that exits early to pin it."
---

# Round 1 fixer-report: the closed-area decision record

Target: `_lym/discussion/decision-record.md`. `support-log.md` is unchanged.
F14 is a `decision`-class finding for the parent, so this report leaves it out. No ruling reached this round.

## Changes

- **F1 (fixed differently)**, D3:
  - `lym area start` refuses while the hub has a host-side process outside the area's scopes. Each kind is found from a fact no record can forge: the host tmux server by the socket's `SO_PEERCRED`, the creel daemon as the holder of `daemon.lock`, and a `runproc`-named pid only when its exe is the installed `lym` and its cwd is under the hub.
  - Before the boot, start removes any socket left in the hub's creel socket directory.
  - `lym area stop` ends those processes and kills the host server last.
  - New `tier2` criterion, which includes a forged record naming a host process.
- **F2**:
  - D13 `window` takes a worktree name and opens it with `openat2` from the hub root.
  - The attach takes the hub root and key as arguments, `fchdir`s into the worktree, and refuses a non-direct child.
  - D7's attach rule points to D13. D3's symlink rule now covers working directories and names `lym reed attach`.
  - D7 also refuses a host cwd under any area root, so a link into an area root cannot hand host lym a fake hub.
  - New `tier1` criterion. The D13 bound now names the worktree name, not a path.
- **F3 (fixed differently)**:
  - D9 routes `proc.RunScopedVia` through `cap-memory` with a held child and low CPU weight. A limit of 0 keeps the caller's cgroup limits.
  - D3 removes `XDG_RUNTIME_DIR` from the server environment.
  - New `tier2` gate-scope criterion. The D3 environment criterion asserts the variable is absent.
- **F4**:
  - D2 defines an area hub: its area file exists, or a scope of its area holds a process. D7, the D3 spawn sites, reed's spawn and the registry use that definition.
  - D8 drops a registry entry only once no scope lives. D7's cwd check also consults the registry.
  - D7 bound and D16 state that host lym and git read agent-written state once the area is off.
  - The old `tier1` D8 criterion is replaced by a `tier2` one.
- **F5**:
  - D9 limits `kill-scope` to pane and run scopes.
  - D9 refuses the launcher and tmux server pids to `cap-memory`.
  - The bound and the D9 criterion are extended to match.
- **F6 (fixed differently)**:
  - D6 grants the installed `lym` through its install directory, citing `installBinary`.
  - D2 lists that directory among the host-side inputs.
  - New `tier1` criterion.
- **F7**:
  - D14 step 2: in Stage 1, the Land row inside an area skips `landing.deploy` with a notice.
  - Step 4: the hand deploy runs from a host shell, in a clone outside the hub of the area file's repository, never from the prime.
  - New `Review:` line.
- **F8 (fixed differently)**:
  - D2's host-side inputs are now a rule: every D6 read or execute grant outside the hub, every directory on `PATH`, every dot-entry of `$HOME`, and `$HOME` itself and the paths above it.
  - The named list stays as examples. Two exemptions are named: the device grants and the hub's creel socket directory.
  - The D2 criterion is extended.
- **F9**:
  - D3 adds the `GIT_CONFIG_*` entries after reed's scrub, which strips only engine prefixes (`internal/reedengine/envscrub.go`).
  - D11 now says the server environment carries those entries.
  - The D3 and D11 criteria are extended, D11's with a push by a process that no agent launch line started.
- **F10 (fixed differently)**: see its reason above. The Constraint is added, and Open risks drops the `TIOCGPTPEER` sentence.
- **F11 (fixed differently)**:
  - The D13 bound says a commit on `deploy_branch` is any commit the token could push.
  - From the deploy clone, `lym area deploy` shows the commits and the diff stat since the last deployed commit it recorded, and asks for confirmation.
  - With no commit recorded, it refuses and names `--since`.
  - D16's non-claim now says the same. The D13 criterion is extended.
- **F12 (fixed differently)**:
  - D6 grants each engine's launcher and installed releases. For Codex these are the `~/.local/bin/codex` link and the releases directory its target lies in, never `~/.codex` itself.
  - D2's `init` list and host-side inputs list them.
- **F13**:
  - The D12 link criterion is replaced by a criterion for the forwarding file.
  - New `tier1` criteria for D3's symlink rule and D5's daily refresh under an injected clock.
- **F15**:
  - New D17 holds the four PATTERN background changes.
  - Notes keep only the probe hint. Scope names D17, D14 step 2 includes it, and a new `Review:` line covers it.
- **F16**:
  - D3's "lym in a pane", D5's `connect` criterion and D7's root-step criterion move to `tier2`.
  - The two D13 `window` criteria move to `tier3`.
- **F17 (fixed differently)**: `lym area deploy` refuses a commit not on the fetched branch. The refusal names two ways forward: wait for the push and run again, or `lym area deploy --drop`. The criterion is extended.
- **F18**: D7's bound and D16 state that no host program runs git over an area hub, a shell prompt and file-manager or editor git integrations included.
- **F19 (fixed differently)**: see its reason above.

This round has no gate, since the target is a decision record and changes no code, and no test was added, so nothing was red-checked.

## Self-check

- fix-claims, BLOCKING: the `runproc` records lie in the hub, not under the host temp root, so `lym area stop` could end agent-named host pids. Fixed differently: a record-named pid now counts only through its exe and cwd; see F1.
- fix-claims, LOW: the `TIOCSTI` Constraint described the effect of `0` wrongly. Fixed: the Constraint is reworded.
- fix-consistency, MEDIUM: D2's exception missed the hub's creel socket directory under the creel root. Fixed: added to the exceptions.
- fix-consistency, LOW: D3's spawn-site and reed-spawn sentences still said "area is on". Fixed: both say "area hub (D2)".
- fix-consistency, LOW: D16's deploy non-claim still said "landed lym code". Fixed: it now says any commit on `deploy_branch` the token can push.
- fix-consistency, LOW: the D3/D7/D13 criterion still passed a path to `window`. Fixed: `window` refuses the name `x/wt`.
- fix-consistency, LOW: the start refusal and the stop named different `runproc` record locations. Fixed, merged with the fix-claims BLOCKING above.
- fix-proposal, BLOCKING: forged `runproc` records steer start and stop. Fixed, merged with the fix-claims BLOCKING above.
- fix-proposal, MEDIUM: the `legacy_tiocsti` refusal rests on a false premise, and upstream defaults `LEGACY_TIOCSTI` to y. Fixed: the refusal is removed and the criterion reverted; see F10.
- fix-proposal, MEDIUM: the first Stage 2 deploy shows only one commit's diff stat. Fixed differently: a refusal naming `--since`; see F11.
- fix-proposal, LOW: a not-on-branch refusal whose way forward never completes. Fixed: `--drop` added; see F17.
- fix-way-forward, MEDIUM: the deploy refusal leads nowhere for a commit that never arrives. Fixed, merged with the fix-proposal F17 finding.
- fix-way-forward, LOW: the `legacy_tiocsti` refusal names no way forward. Fixed by removing the refusal.
- fix-way-forward, LOW: `lym area stop` run from a pane of the host server kills itself first. Fixed: the host server is killed last.
- fix-way-forward, LOW: the area-root cwd refusal had a way forward that cannot be followed and an unclear exemption. Fixed: every verb refuses there, naming "run it from a directory outside every area root".

## Disputed

None.

## Deferred

None.

## Rulings

None.
