```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions.** The record has no plan and no `Added after Discussion` entries. Its `## Goal` holds two points:
- **G1:** the documented record command carries `--host local`, or the gate defaults to local when the worktree path is not on the farm.
- **G2:** a failed save names the host the run executed on.

**Changes and what they trace to:**
- **C1** — the `recordCommand` constant gains `--host local`, plus its new comment line (`internal/testkit/tmuxrec/recordings_realtmux_test.go:28-29`). Traces to G1.
- **C2** — `source.command` in the four `testdata/*.json` recordings gains `--host local` (diff 002, line 2 of each file). Traces to G1, since a recording's source line also documents the record command. The other choice is to count it as forced by C1, so the recordings name the command the constant now writes. No code reads `Source.Command`: the only reference is `recordings_realtmux_test.go:80`, which passes `recordCommand` when it records. So no test forces this edit, but it is no unrequested scope either.
- **C3** — `tmuxrec.Save` names the host in a failed write, with the `machinename` import and the new Save doc lines (`internal/testkit/tmuxrec/tmuxrec.go:40,203-216`). Traces to G2.
- **C4** — a new package doc line saying the write runs only on the machine that holds the directory (`tmuxrec.go:23`). Forced by C1: it keeps the package doc in step with the command's new placement. This is a forced doc edit, not new scope.
- **C5** — the new `save_test.go` test `TestSave_FailedWriteNamesTheHostItRanOn`. Forced by C3 as its test, so it traces to G2.

**Decisions and what builds them:**
- **G1** is built by C1 and C2, with C4 as a forced doc edit. The entry offers two ways; the diff takes the first, `--host local` in the command, which the entry allows. The manifest's search found no other document that spells this record command (`docs/overview.md:2264` names the package but no command), so nothing documented is left without the flag.
- **G2** is built by C3, with C5 as its test.

**Findings:** none. Every change traces to G1 or G2 or is an edit a traced change forces, and both goal points are built.

Tool calls:
1. A grep in `internal/testkit/tmuxrec` for readers of `Source.Command` and `recordCommand`. My context did not show whether any code or test reads a recording's `source.command`, which decides whether C2 is forced or unrequested.

I created no throwaway repositories.
