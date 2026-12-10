```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete input and judged the result.

**Each function or branch, the case I ran, and the result**

- **`run()`, `root.Find(args)` gate** (`cmd/lym/main.go:108`):
  - `args=[]` (main hands over a non-nil empty slice): Find returns the root, which is not in the mount, so the call goes to `RunRoot`. Correct.
  - `["bogus"]`: `legacyArgs` makes Find return an error, so the call goes to `RunRoot` and gets the lym envelope. Correct.
  - `["-v","tenter","bogus"]`: `stripFlags` keeps `tenter`, because `-v` is a count flag with a NoOptDefVal and takes no value. The target is the tenter root, so `runTenterMount` runs. Correct.
  - `["tenter","--","x"]`: routes to the mount, and tenter's `RunE` refuses `--` as the verb. Same as standalone.
  - `["__complete","tenter",…]`: run's Find goes before cobra's `ExecuteC` adds `__complete`, so Find errors and the call takes `RunRoot`, as before the change. Correct.
  - Without `TraverseChildren`, `ExecuteC` resolves through the same `Find` on the same args, so the routing check and execution cannot disagree. Correct.
- **`runTenterMount`** (`cmd/lym/tentermount.go:124`):
  - nil error gives 0.
  - `*ExitError{3}` (the program exits 3) gives 3, and a program a signal ends gives 128+n. Correct.
  - A non-`*ExitError` error gives 125 and prints nothing. Tenter's own `main` prints `tenter: <err>` first (`cmd/tenter` main in tenter@v0.2.0). On this path the root hook returns nil, every flag error goes through tenter's `FlagErrorFunc`, and no `Args` validator fails. So no such error is reachable today. Finding 1, NIT.
- **`main()` after the mount**: `lymtemp.Remove` still runs once `run` returns, as a no-op when no run directory was made, then `os.Exit(code)`. Correct.
- **`inTenterMount`**:
  - `cmd=nil` gives false.
  - The lym root gives false (no annotation).
  - The hidden role `__tenter-confined-child` reaches the tenter root through `Parent()`, so it gives true. Correct.
- **`newTenterCommand`**: it replaces the whole `Annotations` map of tenter's root. Tenter v0.2.0 sets no annotations there (`newCommand` in `cli/command.go`), so nothing is lost today. Correct for v0.2.0.
- **Root `PersistentPreRunE` early return** (`cmd/lym/main.go:318`): with traverse hooks on, executing `tenter run` returns nil before `checkAreaHub`, and tenter's own no-op hook runs after it. Correct, and it matches the design.
- **Hidden-role re-exec**: `roleCommand` builds `[argv0,"tenter","__tenter-confined-child",<port>]`. In the re-exec, `run` finds the child command, which is in the mount and has `DisableFlagParsing`, so `RunE` gets its arguments unparsed. Correct.
- **`areaContract`** (`internal/areacli/show.go:25`):
  - With `NetworkPolicy{none, deny}`, `CheckNetwork` passes (Proxy nil, LocalTCP valid), so there is no panic, and `Network` is then overwritten with the v0.1.0 string byte for byte.
  - `Signals` (`scopedReach`) is the same string in both versions.
  - With empty rules, Inside and Connect come out as empty slices, which serialise to `[]` as before.
  - The area's access names (read/write/exec/ioctl/connect) never give MakeSocket without WriteFile, so the Sockets lists match v0.1.0.
  - Correct: the contract is byte-identical.

**Findings**

1. **NIT · design · `cmd/lym/tentermount.go:124-126` (`runTenterMount`)**: for an error that is no `*cli.ExitError`, tenter's own binary prints `tenter: <err>` before exiting 125, but `lym tenter` exits 125 with no line. This contradicts the doc comment's "answers the exit status tenter's own binary exits with … nothing is added". Evidence: tenter@v0.2.0 `cmd/tenter` main prints the line when `!errors.As(err, &exit)`, and `cli/exit.go` `ExitStatus` returns `exitRefused` for that case. No path in the current tenter v0.2.0 tree reaches it (the hook returns nil, flag errors go through `SetFlagErrorFunc` in `cli/command.go:200`), so this is a latent parity gap and nothing breaks today.

No other correctness defects in this lens. The root persistent flags (`--json`, `-v`, `--envelope`) changing what `lym tenter` does is outside this lens and is left to the handler.

Tool calls: none. I created no throwaway repository.
