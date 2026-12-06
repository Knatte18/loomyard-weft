```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with one concrete input each.

**Functions and cases run**
- `ContractOf(Ruleset(geometryOfHub(), file))`:
  - `/dev/ptmx` (write_file|ioctl) goes to Write, the creel directory (make_sock|remove_file) to Sockets, and the supervisor socket and connect rows (resolve_unix alone) to Connect only.
  - A nil ruleset gives empty, non-nil slices, which marshal as `[]`.
  - Correct.
- The `ContractOf` host exits and constants:
  - `attach-scope` is left out because `attach_linux.go:58-63` refuses a caller with a seccomp filter, and `restrict_linux.go:45-46` puts one on every process inside.
  - The network claim holds: `restrict_filter_linux.go:23` lets connect through, and the ruleset handles no network right.
  - The signals claim holds: `restrict_linux.go:134` sets both scopes.
  - Correct.
- `describeArea` with `gatherMachine` run once and passed to `hostGeometryOf`: it behaves the same as the old `hostGeometry` path. Correct.
- `describeArea` when the session part fails: the whole verb fails, including the hub rules it could still print. This is acceptable only because the session error path is sound; see F1.
- `describeSession` with `task=""`: it uses the `<task>` stand-in, then `NamedWorktree` reads `<hub>/<task>-weft/.lym-anchor` from disk. **Defect (F1).**
- `describeSession` with `task="."`, `".."`, `"a/b"` or a NUL: refused, and the message names the way forward. Correct.
- `describeSession` with `task="foo-weft"`, `"_bolt"` or the prime's directory name: it passes validation and prints a narrowed contract that no session would get. **Defect (F2).**
- `describeSession` with `task` naming a worktree that does not exist: it prints the contract without an error. This matches the stated design of reading nothing in the hub. Correct.
- `describeSession` when `SessionRuleset` fails: `geom.AreaRoot` is always in the hub ruleset, and the hub root rule is always there, so it does not fail. Correct.
- `describeSession` with `FarmDir` when the farm directory does not exist: Connect lists it, but `sessionPlaces` (`areacli/session.go`, `ifExists(...)`) grants it only once it exists. **Defect (F3).**
- `describeSession` `LymDir`: `m.lymDir` is the running binary with links resolved, the same value the real session uses. Correct.

**Findings**

F1 — BLOCKING, design, `internal/areacli/show.go`, `describeSession` (the `lymcwd.NamedWorktree(hubPath, task)` call)
- **Summary:** show, a host process outside the area, reads a file under the hub with `os.ReadFile`, which follows symbolic links. This breaks the package rule in `internal/areacli/doc.go:6-7` that it reads nothing under the hub but the switch, opened with no link followed. It also contradicts the new doc line "show reads nothing in the hub for it".
- **How it fails:**
  - A process inside the area can make `<hub>/<task>-weft/.lym-anchor` a symlink to any host file. That file's text is read, and `ValidateAnchorRel` repeats it in the error with `%q` (`lymcwd/anchor.go:58-66`), so show prints a host file's contents.
  - If that path is a FIFO, show blocks forever.
  - Without `--task` it still reads `<hub>/<task>-weft/.lym-anchor`.
- **The read is not needed:** neither `WorktreePath` (`lymcwd.go:58-60`) nor `fabricengine.RecordsWorktree` (`fabric.go:106-107`) uses `AnchorRel`.
- **Fix:** use `NamedWorktreeThrough` with a no-link reader, as `slackcli/wiring.go:268-285` does, or build the `Location` without the anchor read.
- **Evidence:** `lymcwd/lymcwd.go:101-103`, `lymcwd/anchor.go:181-194`, commit c43c00caa.

F2 — LOW, design, `internal/areacli/show.go`, `describeSession` (the task validation)
- **Summary:** `--task` accepts a records sibling (`foo-weft`), `_bolt` or the prime's directory. show then prints a narrowed session contract that no session of that worktree gets, with a nonsense records path (`weftname.SiblingPath(hub, "foo-weft")`).
- **Fix:** refuse names that are not a task's warp worktree, as `fabricengine.RequireWarpWorktree` does (`fabric.go:115-121`).

F3 — LOW, design, `internal/areacli/show.go`, `describeSession` (`FarmDir`)
- **Summary:** the session contract always lists the farm directory under Connect. The enforced session grants it only once it exists (`areacli/session.go`, `sessionPlaces`, `ifExists`). The printed output carries no mark of this, so it can overstate what is enforced. Only the Go doc comment says so.

Tool calls:
1. Read `internal/areacli/geometry.go` (`machine`, `gatherMachine`, `hostGeometry`/`hostGeometryOf`) and `areaengine/env.go`'s TMPDIR names, to check the refactored geometry path and where the run directory comes from. My context did not have those spans.

No throwaway repositories created.
