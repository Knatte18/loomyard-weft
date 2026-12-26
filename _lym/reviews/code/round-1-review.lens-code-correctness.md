```yaml
lens: code-correctness
outcome: reported
```

Task: run every function, branch and error path the diff changes against concrete inputs, for the code-correctness lens. I traced by reading and ran nothing.

**Cases run**

`openDestinationDir` (`internal/quarrycli/move.go:184-200`)
- `.scratch/x.go` with a link: `Rel` gives `x.go`, and the root is the link target. Correct.
- `.scratch` or `.scratch/`: the name is `.`. `Stat` succeeds, then `ReadFile(".")` fails on a directory before any write. Correct.
- `""`: `Rel` gives `..`, so `repoRoot` is used and `Stat("")` fails. Correct.
- `sub/../.scratch/x.go` and `../<worktree>/.scratch/x.go`: both clean to a path under the link, and stay confined to its target. Correct.
- `.scratch/../sub/c.go` and `.scratch/../../x`: not under the link once cleaned, so the uncleaned name goes to the `repoRoot` root, which confines it. Correct.
- Absolute path: `Join` puts it below `repoRoot`, so it is not under the link, and `os.Root` refuses it. Correct.
- Missing `.scratch` or a plain directory: `IsLink` returns false with no error, so `repoRoot` is used as before. Correct.
- Dangling link, or a link to a file: `OpenRoot` fails, and the error returns before any write and before the `defer`. Correct.
- `IsLink` fails: its error is returned. Correct.
- `Rel` fails: this needs a relative path on one side. Both are absolute, and the fallback is the stricter root. Correct.

`moveLines` (`move.go:86-164`)
- New file, `at` is Append: `ErrNotExist` is tolerated, `MkdirAll(".")` runs, the destination is written, then the source. Correct.
- Missing file with `:3`: the read error returns with nothing written. Correct.
- Existing scratch file with `:line`: read and written through the same root and name. Correct.
- Hard link in scratch to the source: `same` is true, the source is replaced, the second check is false, and the scratch name is replaced through its own root. Correct.
- `.scratch` linking to a directory inside the worktree, with the destination being the source: `same` is true on both checks, so there is one write. Correct.
- Source write fails after the scratch write: the block is in both files, and the message carries the caller's full spelling. Correct.
- The answer's `to` is the caller's spelling, not the name inside scratch. Correct.

`sameFile` (`move.go:204-217`)
- Identical spellings, with the `Clean` shortcut removed: both `Stat` calls reach one inode, before and after the rename. Correct.
- Missing destination returns false. A link in scratch leading out of it returns an escape error. Correct.

`replaceFile` (`move.go:222-268`)
- `dir.Name()` is the link path: both sides go through `EvalSymlinks`, so `Rel` gives the right name. Correct.
- Link inside scratch to another scratch file: the target is rewritten and the link stays. Correct.
- Link inside scratch to a missing file: refused, but the message drops the `.scratch/` prefix. See the finding.
- Write, chmod or rename fails: the temporary file is removed through the same root. Correct.

`PersistentPreRunE` (`internal/quarrycli/cli.go:69-77`)
- Hub, anchor `.` or `sub`: the link is at the anchor and the destination is relative to the worktree root, so `sub/.scratch/x` matches. Correct.
- Standalone: `loc` is not read, and the root and anchor are both cwd. Correct.

`ScratchLinkPath` (`internal/fabricengine/scratchlink.go:63`) and `darnDeps` (`internal/loomcli/darnwiring.go:238`)
- The path is the same as before the change. Correct.

**Findings**

1. **Severity:** NIT. **Class:** design.
   - **Location:** `internal/quarrycli/move.go:233`
   - **Summary:** For a destination such as `.scratch/notes/l.go` that is a link to a missing file, the refusal names `notes/l.go`, a path that does not exist relative to the repository.
   - **Evidence:** `openDestinationDir` returns the name relative to the scratch directory (`move.go:194`). `moveLines` passes it to `replaceFile` (`move.go:157`), which prints it (`move.go:233`). The source is left unchanged, so only the message is wrong.

**Tool calls:** none. No throwaway repository created.
