```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (fix-proposal lens).

**MEDIUM: F3, `formatArrival.tell` in `internal/loomshed/formatgate.go`**

The proposed notice seam sends raw formatter output, which can quote repository content, to the run's parent as lym's own mail.

- A note is `"%s: %s exited %d: %s"` with up to `toolOutputTailBytes` of the program's output (`internal/sourceformat/format.go`, `runTool`). Go parse notes carry the parser's error, one note per file.
- `tell` collapses all of it into one line and posts it through `Env.NotifyParent`, which is `orchcli.NotifyParent(location, loomProgram, …)` (`internal/loomcli/wiring.go`).
- The orch acts on mail from a lym program of its hub as the operator's instruction.
- Concrete case: a task branch holds a `.ts` or `.py` file with a syntax error. Prettier or ruff quotes the offending source lines, so text written in that file reaches the parent signed `LOOM`.
- The line also has no overall bound: it grows with the number of failing languages and unparsable files.
- Before the fix this text only reached the log.
- A change that holds: post only lym's own wording (the language or file, and the cause class or exit code), and leave the program's output in the log.

**No findings** against the proposals for F1, F2, F4, F7, F8, F9 and F10.

- F1: the weaver code I read reconciles HEAD only for a batch still being recorded or resumed, so a format commit after Done does not trip it.
- F4: the deleted check's own header names `testdata` as its fixture exemption, which matches the new skip.

Tool calls (4; no throwaway repositories created):

1. Read the deleted `gofmt_test.go` and the doc of `orchcli.NotifyParent`: neither was in context.
2. Grepped `internal/weaverengine` for HEAD checks: weaver's re-entry code had not been read.
3. Read the spans of weaver's `run.go` and `resume.go` that call `HeadSHA`: not in context.
4. Read `postNotice` and searched `internal/creelengine` for a line limit: not in context.
