```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's F1 proposal as the fix carried it out.

**MEDIUM**: the new no-package-tool branch in `machine.provision` (`internal/farmserve/provision.go`, the `m.toolBelowFloor("fails lym's floor, and the farm has no package tool")` call). The refusal reads cached tool lines that nothing in this branch ever invalidates, so the way forward it names does not clear it.

The F1 proposal said "the branch has not invalidated [m.toolLines()], so no forgetToolLines call is needed there". That holds for the first read only.

Concrete case:
1. A non-root server runs on a machine with `git version 2.40.1`. The first Provision reads and caches the line (`toolLines`, `toolsRead = true`) and is refused with "upgrade git on the farm machine, then run `lym gate farm pair` on the hub's machine, which starts the farm again".
2. The operator upgrades git and pairs again. While the server still runs, a new start only hands it the pairing (`serve.go`, `Run` doc: "When another server holds the lock, Run reads the pairing and hands it to that server"). `join` then calls `d.replace` or `startLocked` on the same `machine`.
3. The next Provision gets the cached 2.40.1 from `m.state`, so `packagesToInstall` adds `git`, and `toolBelowFloor` refuses again.
4. The cache is cleared only by `forgetToolLines`, which `provision` calls only after a successful install, and this branch never reaches that. The refusal therefore lasts until the server process is replaced.

The install path does not stick this way: its next Provision installs again, forgets the lines and re-reads them.

A change that resolves it is to call `m.forgetToolLines()` in the no-tool branch before `toolBelowFloor(...)`, so the check reads the machine's current git and tmux. The reach is small, since only the `-test-root` mode has no package tool.

I built no other breaking case:
- A tool that is missing or whose line does not parse is still admitted.
- Outside the non-root mode `AptGet` defaults to `apt-get`, so the branch is not reached there.
- A non-root farm with a below-floor tool was already refused on the base, because `apt-get` could not lock, so no setup that used to work now fails.

Throwaway repositories created: none.

Tool calls:
1. One grep over `internal/farmlisten`, `internal/farmserve/handoff.go` and `launch*.go`, `internal/farmwire`, `internal/gatecli/farm*.go` and `cmd/lymfarm/main.go` for kill, pair and tool-line flags. My context did not show whether pairing again restarts a running server, or whether another caller of `forgetToolLines` exists in those files. The matches showed neither a restart on pairing nor such a caller, and the hand-off behaviour above rests on `serve.go`, which was already in context.
