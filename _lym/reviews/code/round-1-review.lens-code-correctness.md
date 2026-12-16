```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff in `b461454af..HEAD`, run case by case.

**List: function or branch, case run, result**

`internal/tenting/tenting.go`
- `forAgent`, outside a tent, account declared: `account_dir` is the reader's directory. Correct.
- `forAgent`, inside, `account` nil or either field empty: `declaredAccount` refuses before the swap. Correct.
- `forAgent`, inside, policy with no account placeholder: the resolver is never called and no directory is made. Correct.
- `forAgent`, inside, shipped policy, code that runs a binary it linked under `TMPDIR` (what `go test` does): the start passes but the binary cannot run. **Wrong, finding 1.**
- `emptyAccountDir`, `tempRoot` fails or `SessionDir` fails (owner missing): wrapped, and the start fails. Correct.
- `emptyAccountDir`, path is a link or has another mode: `MkdirPrivate` refuses. Correct as a refusal.
- `emptyAccountDir`, directory already there with content from an earlier start: accepted as empty. **Wrong, finding 2.**
- Nested start with no `rm-guard` in the directory: `ResolvePathGrants` skips the missing path. Correct.

`internal/shuttleengine`
- `withoutAccountVariables`, nil resolver: nil, so a declared account still refuses. Correct.
- `withoutAccountVariables`, resolver error, nil `Env`, or an `Env` value that is already empty: error passed on; empty map; still removed. Correct.
- `codeRunConfinement`, outside a tent: variables unchanged. Inside: `CLAUDE_CONFIG_DIR` becomes `env -u`, and `TentEnv` is kept. Correct.

`internal/shuttleengine/claudeengine/tentconfig.go`
- `confinedLaunch`, inside, login unreadable: not read, and the path is returned. Correct.
- `confinedLaunch`, inside, account whose confined directory was never made: only the name is used, and `forAgent` replaces it. Correct.
- `confinedLaunch`, outside, ready step fails: error returned. Correct.
- `confinedLaunch`, empty `Account`: default name. Correct.
- `readyRmGuardDir`, missing, existing directory, link, or regular file: made, kept, or replaced. Correct.
- `readyRmGuardDir`, `Lstat` fails for another reason: the error is dropped, but `MkdirAll` then fails and reports the same path. Correct.
- `readyRmGuardDir`, `Remove` fails: wrapped. Correct.

`internal/gitshim/read.go`
- `revert` in every form: refused with `wayRevert`. Correct.
- The advised sequence, run in a throwaway repository on a commit that modified, deleted, renamed and added files: `restore`, `add`, `commit` gave back the first commit's tree exactly. Correct.
- `restore --source=HEAD~`: not in the table, so it passes. Correct.

`agentpolicy/grants.yaml`
- `claude-rm-guard`, directory present: read and exec add to the account grant's write, so the wrapper runs. Correct.

**Findings**

1. **BLOCKING, design. `internal/tenting/tenting.go`, `forAgent` (the inside-a-tent branch, with the `PlaceholderTmpdir` value).** The nested start now passes, but a `go test` tier still cannot run its test binaries, because the nested `TMPDIR` lies where the outer tent grants no execute.
   - The gate's session owner is its own run directory (`internal/shuttleengine/tenter.go:73`, `lymtemp.Dir()`). Inside the tent, `resolveRootPath` (`internal/lymtemp/root.go`) takes the root above the session's `TMPDIR`. The nested `tmpdir` is therefore `/tmp/lym-<uid>/s<other hash>`, a sibling of the session's own directory.
   - The outer policy grants exec only on its own `${tmpdir}`; the rest of the root is `lym-temp: [read, write]` (`internal/tenting/agentpolicy/grants.yaml`, grants `lym-temp` and `tmpdir`).
   - tenter's `docs/nested-starts.md` says "the program gets an access only where both starts allow it". The nested exec grant on that sibling therefore has no effect.
   - The hub's tiers are `go test -json …` (`_bolt/_lym/config/gate.yaml:7,17,31,42,53`). The policy's own comment says "go test and go run run the binaries they link under TMPDIR". No production code or hub config sets `GOTMPDIR` for a local run.
   - Expected result: `fork/exec …/x.test: permission denied` for every package, so the goal "the tier still runs" is not met. I derived this from the grants and did not run it.
   - The new nested test only runs `echo built >built.txt` in the worktree, so it cannot show this.
   - Fix: give the nested start a temp directory beneath the session's own `TMPDIR`, and have the nested test run a script it writes under the nested `TMPDIR`.

2. **LOW, design. `internal/tenting/tenting.go`, `emptyAccountDir`.** "Empty" is not ensured when one process resolves a second confinement.
   - The path is fixed per session owner, and `MkdirPrivate` checks type, mode and owner, never content. The code of the first start can write there, through both the `account` and `tmpdir` grants.
   - A link left at `no-account/rm-guard` makes the next start of that process refuse, since tenter refuses a grant through a link in a writable directory (tenter `internal/grants/resolve.go:75-83`). A changed mode on `no-account` refuses it too.
   - `CodeRunConfiner` resolves at each call (`internal/hubgeom/coderun.go:18-21`). A `gate test` call resolves once (`internal/gatecli/tenting.go:20`), so it is not affected.
   - No account content leaks; the harm is a refused start and a doc comment that says more than the code holds.
   - Fix: make a fresh directory per call inside the session directory.

**Tool calls**
1. Searched for `GOTMPDIR`/`TMPDIR` in production Go and the hub's tier commands: the manifest did not show what temp directory or command a tier uses.
2. Searched `claudecli`, `orchcli` and others for in-tent checks, and read `OperatorLaunch`: needed to see whether another caller reaches `confinedLaunch` inside a tent. It gave no finding.
3. Searched `gatecli` and `cardverify` for uses of the confinement, and tenter's execute right: needed to confirm that the tier shell runs in the resolved confinement and that write carries no execute.
4. Ran the `git restore` sequence in a throwaway repository: git's behaviour was not in context.

Throwaway repository created and removed: `.scratch/gitcheck-code-correctness`.
