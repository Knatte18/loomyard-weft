```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (code-scope lens).

**Decisions** (the board entry's `## Goal`, from `_lym/discussion/decision-record.md` lines 16-20; the record has no `Added after Discussion` entries):
- G1: an operator verb that starts an interactive program, such as `lym claude login`, hands it the terminal itself, not the readable-output pipe.
- G2: one broad test checks that an interactive program the verb starts sees its stdin and stdout as a terminal.

**Per change:**
- C1. `output.SummaryWriter.Underlying` (`internal/output/summarywriter.go:60`), `clihelp.TerminalWriter` (`internal/clihelp/readable.go:61-70`) and the call in `runOperatorSession` (`internal/claudecli/machine.go:224`): traces to G1. It covers `login` and `run`, which share `runOperatorSession`.
- C2. Package-doc lines in `internal/claudecli/doc.go:37-38` and `internal/clihelp/exec.go:17-18`: forced by C1, since they document the new behaviour of their packages.
- C3. The last step of `TestOperatorVerbs_RegisterLoginAndRunOnAnAccount` (`internal/claudecli/operator_test.go:130-156`), the fake-claude terminal probe (lines 36-48), and `terminal_linux_test.go` with `terminal_other_test.go`: traces to G2. It extends the existing broad test instead of adding a new one.
- C4. The outcome lines in `docs/research/README.md:324` and `docs/research/area-outside-needs-survey.md:9-10`: forced by C1, because PATTERN-research-preamble requires a change that acts on a study to update its preamble and index entry in the same change.

**Per decision:**
- G1: built by C1, documented by C2. Every other interactive child in the tree already takes the terminal directly: `configengine.DefaultEditor` (`internal/configengine/edit.go:63`), `reedcli.runAttachChild` (`internal/reedcli/attach.go:163`), `internal/areacli/attach.go:136` and `internal/areacli/session.go:83` all wire `os.Stdin`/`os.Stdout`/`os.Stderr`. No other operator verb hands an interactive child the summary writer, so G1 needs no further change.
- G2: built by C3.

**Findings:** none. Every change traces to G1 or G2 or is forced by one, and both goal points are built.

Tool calls: none. Everything I needed was already in the inherited context.
