```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each branch and function the diff adds or changes on a concrete input.

**Branches and the case I ran for each**
- `walk`, a batch of writable entries whose paths hold a space (`a b`, `sub dir`) or a glob (`g*`). I ran this for real in bash and dash. Each entry printed one `write 3 <dev>:<ino> <path>` line, with no globbing and no splitting at the space. **Correct.**
- `walk`, a batch with no writable entry: `exit 0`, nothing printed, and no stat process starts. **Correct.**
- `walk`, a batch holding a path with a newline (`n\nl`), which is a stat that fails for some entries but not all:
  - GNU `stat -c` printed real lines for the good entries and still exited 1.
  - The fallback then ran `stat -f`, which on GNU means file-system mode. It took the format string as a file operand and printed file-system blocks; `writableOf` ignores those.
  - It also failed, so the last fallback printed `write 3 - <path>` for every entry in the batch, including the fragments `…/t/n` and `l`.
  - Result: every entry in the batch counts, the good ones too. **Wrong, but it fails closed** (finding 2).
- `walk` with `bits` set: chmod `u+bits`, test every entry, chmod `u-bits`, then stat. The modes are restored before stat, and stat needs no write. **Correct.**
- `beneath` when find fails or cannot list `$1`: `|| true` swallows the status. Before the diff, the `[ -n "$(find …)" ]` form swallowed it the same way, and the Check doc says such a tree is not judged. **Correct.**
- Main loop, missing path whose nearest directory cannot be written, as the last write path with no read paths: the `if` form leaves status 0. The old `&&` chain left 1, which would have been a refusal. **Correct.**
- Main loop, existing regular file, the same file inside the start and on the host: `entry_in` prints the file's dev:ino, and the identities match, so it counts. With a private copy in /tmp the identities differ and it does not count. `beneath` is skipped for a file. **Correct.**
- Main loop, existing directory inside the start's private tmpfs (`git-shim`):
  - `opens` succeeds and `entry_in` prints the tmpfs identity (for example `65:11`). The host has a different one, so it does not count.
  - The walk beneath finds `git-shim/<hash>`, a read+exec grant. `writes` fails and no chmod applies, so nothing is printed.
  - The shim root is not counted. **Correct.**
- Main loop, existing directory the shell cannot write, with a host directory bound beneath it: `opens` fails, the walk still runs, and the bound entry's line carries the host's identity, so it counts. **Correct.**
- Main loop, a link on the way: unchanged; `entry_in` uses `stat -L` on the link's directory. **Correct.**
- `writableOf`:
  - `-` counts.
  - Differing identities do not count.
  - A host path that is missing (`!known`) counts. So a tent-only entry the walk finds with no host twin counts, which is the documented contract.
  - Outcome matches the rewritten docs. **Correct.**
- `checkStart` git-write message: a format change only, with arguments in the same order, and the `way forward:` clause is kept. **Correct.**
- `tentGuards` plus the probe, run with the production guard `userStateDir` (`~/.local/state/lym`) under the shipped policy: the walk beneath reaches `claude-tent/<n>`, the `account_dir` write grant bound from the host. Its writable files carry the host's identities, so `userStateDir` counts. `checkStart` then falls through to the second refusal ("lets a start write or redirect …"). **Wrong for the Goal** (finding 1).

**Findings**

1. **BLOCKING, design.**
   - Location: `internal/tenting/writeprobe.go` main loop / `beneath`, as reached from `internal/shuttleengine/tenterreach.go:108` and `internal/shuttleengine/tenter.go:230`.
   - Summary: under the shipped policy every tented start is still refused, only by the generic write refusal on `~/.local/state/lym` instead of the git-shim one.
   - Cause: `tentGuards` guards `userStateDir`. The shipped `account_dir` read-write grant lies beneath it at `claude-tent/<n>`, so the walk counts host files there.
   - Evidence:
     - `tenterreach.go:108` (`userStateDir` in `paths`)
     - `internal/tenting/agentpolicy/grants.yaml:130-131` (`${account_dir}` read, write)
     - `internal/shuttleengine/claudeengine/doc.go:142` (`claude-tent/<n>` under the per-user lym state directory)
     - The diff's own test, `agentpolicy_hub_linux_test.go:44-46` with `want := []string{stateDir, ownPath}`, pins that the state directory counts in this layout.
     - The Goal says the fix "must cover every existing guarded directory".

2. **LOW, design.**
   - Location: `internal/tenting/writeprobe.go`, the `walk` script's final stat line.
   - Summary: when stat fails for any one entry in a batch, every entry in the batch is printed with `-`, so writes into the private home count.
   - Why: GNU stat exits non-zero on a partial failure after printing the good lines. The `stat -f` fallback is file-system mode on GNU, and the `for` fallback then marks the whole batch.
   - Triggers: a path with a newline, split by `IFS=$nl`, or an entry removed between the write test and stat.
   - Effect: a false refusal. It fails closed and is rare.
   - Evidence: the run above, where the good entries got both a `<dev>:<ino>` line and a `-` line, and the fragments `…/t/n` and `l` got `-` lines.

**Tool calls**
- One Bash run of the `walk` script, extracted from `writeprobe.go`, in the throwaway repository `.scratch/gitcheck-code-correctness`, over paths with spaces, a glob and a newline, under bash and dash. My context held only the script text, not its real stat behaviour on a partial failure. The repository is created and removed in the same command.
