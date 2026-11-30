```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision's mechanism end to end on one concrete case and checked the end state against the decision's stated purpose.

## Findings

**BLOCKING — D13 `window` verb with D7: the placement child is a host `lym` verb that D7 refuses and that reads agent-written hub config.**
- Case: an agent asks the `window` verb for `<hub>/wt1`. The supervisor starts Konsole and then calls `kwinplace.Spawn` with Konsole's pid.
- `Spawn` runs `lym reed place-window --hub <hubPath> …` with its working directory set to `hubPath`.
- That is a host-side `lym` process whose cwd is the area hub. D7's root pre-run check refuses it, because `reed place-window` is not on D7's exempt list. So the window is never placed, which misses D13's own purpose: "placed as one opened on the host".
- Exempting it does not fix this. The verb "reads the desktop config there" (`internal/kwinplace/child.go`). It also registers `runproc` records under the hub (`runproc.Register(fabriclayout.RunProcDir(hubPath), …)`), and its window-watch child rebuilds grids from hub state.
- That breaks D13's "no hub config key … applies to it" and D7's rationale against host lym acting on agent-written hub config.
- The D13 criterion only checks the title characters in `place-window`'s arguments, so the gap passes the tests.
- Fix: D13 has to say where placement gets its config and records for an area hub, for example from the area state directory or a host-side desktop file. It also has to add `place-window` and its watch child to D7's exemptions with that bound.

**MEDIUM — D6: the attach client's restriction sequence has no `no_new_privs` and no `TSYNC`.**
- Case: `lym reed attach`'s child process is a cgo lym binary. It calls `attach-scope`, then "applies the hub's ruleset" and then installs D4's filter.
- `landlock_restrict_self` fails with `EPERM` on a thread without `no_new_privs`, which D3's Constraints measured. With no `TSYNC`, only one thread of a cgo process would be restricted.
- The order is written down only for the launcher (D3), so as written every attach refuses or restricts a single thread.
- Fix: D6 should state the launcher's order for the client: `no_new_privs`, then Landlock with `TSYNC`, then the filter with `TSYNC`.

**MEDIUM — D3: `lym area start` after a supervisor death builds a second domain.**
- Case: the supervisor is killed, and the old tmux server, dobby and creel are still alive, as D3 allows.
- The operator runs `lym area start`. It sees "no live supervisor" and spawns a new `supervise` and launcher, which apply a new, sibling ruleset.
- `boot` then finds a running server and starts sessions and watchdogs from the new launcher, in the sibling domain.
- The result breaks D3's rationale (one restriction, so the signal and abstract-socket scopes span the tree) and D9's ancestry check for the old tree.
- D3 says the hub restarts with `lym area stop` and then `lym area start`, but nothing makes `start` refuse here.
- Fix: `start` should refuse, naming `lym area stop`, when the area's scopes still hold processes and no supervisor is live.

**MEDIUM — D3, D9, D10, D11, D12, D8: nothing says how in-area lym knows it is inside an area, or which hub key it has.**
- Case: a pane's `lym` launches a strand and has to choose `cap-memory` over `busctl`. Every "inside an area" branch needs the same choice: D8 reading paths from the registry, D10's config directories, D11's token, D12's relay verb.
- The area file is unreadable inside, because D6 does not grant read on `~/.config/lym/area-*`. The record names no environment marker or other signal.
- Without one, the input to every "inside an area" branch is undefined.
- An agent that hides the signal only lowers its own reach: the bus is refused, so the pane cap falls back to uncapped. That bound should be stated.

**LOW — D3, D6: an operator shell that already carries a seccomp filter cannot attach.**
- `attach-scope` refuses a caller that carries a seccomp filter.
- Run from a terminal whose shell already carries one, such as a sandboxed terminal app or a filtered launcher, `lym reed attach` always refuses.
- The way forward is not named.

**LOW — D5, D8: the creel root grant follows the directory's inode.**
- If a host process removes and recreates `/tmp/lym-<uid>/creel/`, every running area loses cross-hub creel until it restarts.
- Neither the record nor the D16 docs state this.

## Walkthrough list

| Decision | Case | Purpose met? |
|---|---|---|
| D1 | A pane connects to the bus | Met: refused by the ruleset alone |
| D2 | A `write` entry of `~/.config` | Met: refused at start |
| D3 | Cold start | Met |
| D3 | Restart after a supervisor death | Not met (MEDIUM above) |
| D4 | A pane calls `clone3` with `CLONE_INTO_CGROUP`; the attach command's orphan | Met |
| D5 | A hub's daemon starts after the area | Met: covered by the creel root grant |
| D5 | Bus, journal datagram, other hub's tmux | Met: refused |
| D6 | Write checks inside the area | Met |
| D6 | Attach client restriction | Not met (MEDIUM above) |
| D7 | A host verb in `<hub>/x/wt` | Met |
| D8 | An area B pane posts to hub A's daemon (peer credentials, pidfd, `/proc` status and cgroup, deliver and confirm only) | Met |
| D8 | Old-binary daemon | Met: unreachable |
| D9 | Pane cap: filter and ancestry check, then the scope | Met |
| D9 | Relay pid | Met: refused, no filter |
| D10 | Transcript path | Met, given an inside marker (MEDIUM above) |
| D11 | `git push` with the area's credential helper | Met |
| D12 | Relay start through the verb | Met |
| D13 | `window` | Not met (BLOCKING above) |
| D13 | `hibernate`, `deploy` | Met |
| D14 | Probe passes, then stage order | Met |
| D15 | ABI 8 kernel | Met: start refuses |
| D16 | Docs | Review only |

## Tool calls

- One Bash call read `internal/kwinplace/child.go` around `Spawn` and grepped the kwinplace package. My context held only the subagent's one-line summary of `Spawn`, not what the `place-window` child takes and reads.
