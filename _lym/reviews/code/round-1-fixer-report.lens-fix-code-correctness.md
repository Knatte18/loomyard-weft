```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the fix change set (lens fix-code-correctness).

**Finding**

- **LOW:** `internal/sandboxhub/records.go`, `printRecord`'s new `root.Stat` guard (F3). A FIFO standing in place of a records root itself still hangs the records row.
  - Affected roots: `_lym`, `.lym/logs`, `.lym/loom` and `.lym/shed`.
  - Concrete input: the task's session replaces `.lym/logs` with a FIFO, then `lym sandbox <hub> records <slug>` is run.
  - `openRecordsRoots` `Lstat`s the step and rejects only `ModeSymlink`, so it marks the FIFO present and calls `top.OpenRoot(at(name))`.
  - Go's `openRootInRoot` (`$GOROOT/src/os/root_unix.go:64-78`) does `openat` with `O_NOFOLLOW|O_CLOEXEC`, with no `O_DIRECTORY` or `O_NONBLOCK`. The read-only open of a FIFO therefore blocks before `newRoot`'s is-a-directory check.
  - The new comment and the `summary.md` line "A path that is no regular file is refused before it is opened" cover only files under a root.
  - A fix is to refuse in that loop any root step whose `Lstat` mode is not a directory.
  - A FIFO as an intermediate component below a root does not hang, because `rootOpenDir` uses `O_DIRECTORY`.

No other findings. I traced these and they hold:
- the `drift defer` permit and both new `amend_test.go` rows;
- the help-word loop, including `--json`, `lyt --help`, `lyt board --help`, `lyt config --help` and `lyt board list --json`;
- the undeclared-flag value branch and the flags-before-shape order;
- the Bolt shortname check in `readFacts`;
- the removed board read flags against `cmd/lym/sandbox_coverage_test.go`, which checks module coverage only.

No throwaway repository created.

Extra tool calls:
1. Read `cmd/lym/sandbox_coverage_test.go`: it was not in context, and it could have pinned each row's flags.
2. Read Go's `root_unix.go`: the FIFO behaviour of `os.Root` opens was not in context.
3. Grepped `driftengine.Defer` for a second caller guard that would still refuse a sandbox session: it was not in context, and there is none in `Defer`.
