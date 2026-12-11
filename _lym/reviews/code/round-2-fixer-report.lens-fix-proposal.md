```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F11 proposal (copies keep `RanOnTree`), as carried out in c0df1439c.

**1. LOW: Finalize's new format carry has no stated bound**

- **Changed text:** `internal/gatecli/doc.go`, the paragraph "A carried entry keeps the `ran_on_tree`…" under Green record, and the Finalize sentences under Inert paths; `formattedCarries` in `internal/gatecli/green.go`.
- **Summary:** a test that reads source text can fail on the formatted tree while Finalize stands on the pass from before formatting.
- **Case:** `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` (`cmd/lym/filelength_test.go:107`) judges production file length. A file at its cap passes, then the format step adds lines (gofmt expanding a one-line statement list, or ruff or prettier wrapping a long line). Finalize copies the pass with `RanOnTree` true and never runs the test on the tree it lands. Before this fix, Finalize reran it.
- **Evidence:** the justification is still only "a formatter keeps behaviour" (the `formattedCarries` comment), which covers behaviour, not tests of source text. The inert carry states exactly this kind of limit as a `Bound:` line in `doc.go`; the format carry states none.
- **Scope of the change:** the behaviour is what ruling arbiter-r1-bc9b1c asks for, so keep the code. Only a `Bound:` sentence in `doc.go` is missing.

I found no other breaking case:
- Copies are never written to either record.
- A copy of an inert carry stays excluded from the exact-tree lookup.
- A repository commit hook cannot slip other changes into a recorded format pair, since lym's git children override `core.hooksPath` (`internal/gitexec/confine.go:97`).

I created no throwaway repository and committed nothing.

Tool calls (3 of 6):
- Read `internal/sourceformat/step.go`: how the from/to pair is recorded was not in context.
- Grep of `StageAndCommit` in `internal/gitrepo` and the test names in `cmd/lym/filelength_test.go`: neither file was in context.
- Grep for `hooksPath` and `no-verify` in `gitrepo`, `gitexec` and `sourceformat`: hook handling was not in context.
