```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's own proposals that the fixer carried out, looking for cases where they are wrong or break something.

**1. MEDIUM: F7's tolerance also swallows operator-set sizes** (`lymnet/peerengine/start.go#ramRootSizeReason`)

- The tolerance is justified only by drift in WSL's memory, but it also applies when `size.OverrideMB > 0`.
- Case: the recorded size is 32768 and the operator runs `lym peer ram-root 33000`. The verb reports `ram_root_mb: 33000` with no note, `lym peer start` names no Windows script, and `/srv/lf` stays at 32768 until something else makes the script lag.
- `internal/peercli/cli.go` still says "the verb names that script as lacking while its RAM root differs", which this case makes false.
- `internal/peercli/doc.go` likewise says "such as a Windows script whose RAM root differs".
- A sound change is to apply the tolerance only when `size.OverrideMB == 0`, and compare exactly otherwise.

**2. MEDIUM: F4's exception for farm-user WSL rests on a premise that does not always hold** (`internal/peercli/ramroot.go#runRAMRoot`)

- The exception assumes step 1 of the Windows script raises WSL's memory to fit the set size. That works only while the Windows host has that much memory.
- Case: on a 64 GB host, `lym peer ram-root 200000` is accepted. Step 1 writes a `memory=` of more than 200 GB, since `$gb` takes `{wslgb}` as its floor. Step 3 then mounts a 200000 MB tmpfs.
- F4's stated harm, a root larger than the machine's memory so the free-space floor never holds a grant, remains on this path.
- The new text in `cli.go`, `peercli/doc.go` and `docs/gate-farm.md` states the exception without saying that the host's memory bounds it.
- A sound change is for step 1 to fail or warn when `{wslgb}*1024` exceeds `$hostmb`, leaving `.wslconfig` unraised past the host.

The other proposals carried out (F1–F3, F5, F6, F8, F9, F11–F13) gave no breaking case. I made no tool calls and created no throwaway repository.
