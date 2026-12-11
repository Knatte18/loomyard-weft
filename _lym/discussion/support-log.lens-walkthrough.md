```yaml
lens: walkthrough
outcome: reported
```

Walked each decision of the record through one concrete case. I found 1 blocking and 2 medium findings, plus 2 low ones.

**Findings**

1. **BLOCKING, D5 (start spec, prompt-file path):** a host-side read of an agent-named file lets a tent read files outside its grants.
   - Case: a tented writer runs `lym shuttle run` with a prompt file `p.md` in its worktree.
   - `p.md` is a symlink the agent made, pointing at a file outside its grants, such as the account's `.credentials.json`.
   - The broker's check that the file lies inside the target pair passes, because the path does lie there.
   - The detached host runner then runs outside every tent and reads the file's target.
   - That runner hands the content to the new session as its prompt (`Spec.Prompt` is the launch argument). The new session runs inside the tent and holds a file no tented process could read.
   - The run widens the tent's reach, against the project's aim that an agent reaches only the folders it is allowed.
   - Fix: send the prompt text in the request body (the client reads it inside the tent), or resolve every path the broker takes with symlinks followed and refuse one that leaves the pair. Also state the bound in D5.
2. **MEDIUM, D3 and D4 (loom resume from a tented orch):** the orch's `lym loom resume` has no path through the broker, so it breaks while tenting is on.
   - Case: the orch is tented, since every LLM session runs inside tenter, and runs `lym loom resume` on a parked run.
   - `internal/loomcli/driverresume.go`, in `resumeParkedDriver`, types the lym-composed resume line into the driver's pane, in the verb's own process, through `driverSender.SendDriver`, which calls `runner.Send`.
   - D3 has no send request, and its rule makes such a verb refuse inside a tent.
   - D5's host runner covers only a run the broker started. The parked driver's resume is a new send from the calling verb.
   - So the orch cannot resume a parked run, yet D4 names the loom driver as orch scope and the Scope section claims full routing.
   - Fix: give the resume line a broker path, for example a `resume` request in which the broker composes the line itself from the run id, or a relaunch-style replay. Otherwise the record names loom resume as refused inside a tent and says how the orch resumes.
3. **MEDIUM, D3 (verbs that send after a start):** the same gap likely holds for any in-tent verb that sends to a strand after its start (`driverSender`, the account move, tender revive's conditioned send).
   - D3's rule turns each of them into a refusal, but the Scope section lists tender and the account move as routed.
   - The record does not list which routed verbs need a send, so Scope and D3 contradict each other for those verbs.
4. **LOW, D5 (reaping the runner):** the record says the runner is "detached" and registered with `runproc.ChildRecord`, but not that the daemon waits on it with `proc.Reap`, which `PATTERN-child-processes` (Reap children) requires.
5. **LOW, acceptance test for D6:** the tmux-tier test sets `TMUX_TMPDIR` to an empty directory for the caller only.
   - The test must start the creel daemon, and therefore the host runner, with the hermetic server's real `TMUX_TMPDIR`.
   - Otherwise the start fails for a reason unrelated to D6. The criterion does not say which process gets which value.

**Decisions walked**

| Decision | Case | Purpose met? |
|---|---|---|
| D1 | A tented writer posts a broker `start` to creel's existing socket, and `internal/creelcli` fills the seam. | Yes. With the daemon down, the verb fails with creel's way forward. |
| D2 | A gate test's detached runner inside the tent asks for a fixer start. | Yes. tenter's namespace init reparents it inside the pane's tree, so creel's ancestry walk places it as the writer, and `pid_vnr` gives the host pid. |
| D3 | The tented orch runs `lym loom resume`. | No. See finding 2. |
| D4 | A task strand ends another slug's strand. | Yes, the request is refused. |
| D5 | A writer starts a run from a prompt file. | No. See finding 1. |
| D6 | A tented process clears `LYM_TENTED` and dials the socket directly. | Yes. D7's grant check holds, so the dial is refused. |
| D7 | A policy grants `/tmp` while `TMUX_TMPDIR` is unset. | Yes. The check start's connect succeeds, so the launch is refused, naming the socket. |
| D8 | Tenting is off and `lym shuttle run` runs. | Yes. The verb takes the in-process path, unchanged. |

**Tool calls**
1. Grepped loomcli, gatefixer and gatecli for sends. My context lacked whether the loom and gate verbs type into panes after a start.
2. Read `internal/loomcli/driverresume.go`, the area around `resumeParkedDriver`, to confirm that the resume sends a typed line from the verb's own process. My context had only the seam's declaration.
