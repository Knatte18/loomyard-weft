---
round: 1
focus:
  - "internal/reedcli/attach.go `Args: cobra.NoArgs`: does the refusal of a positional word (bare, such as `help`, and after `--`) come before every pre-run and run step that could boot or attach, with help still printing and exit code and envelope matching a usage error; does any caller that runs `reed attach` (shortcuts, the terminal window, VS Code tasks) pass it a positional word?"
  - "cmd/lym/exitcode_test.go: does the new row fail without the fix for the stated reason, and can an accepting attach really reach no tmux session from t.TempDir(), given where the temp directory may resolve under the gate; do the added t.Chdir, the doc comment, the test name and the testtiming:keep line still describe what every row checks?"
  - "docs/research/area-trial-lyt.md correction: is each claim supported, in particular that the trial's own output of the call shows the help was printed, and that the `help` and `-- --help` forms attached; does the rest of the report, its frontmatter outcome and the docs/research/README.md entry agree with it and follow the repository's rules for research reports?"
  - "internal/reedcli/doc.go and the attach verb's help text and comment: do they state the new refusal consistently and by the repository's comment conventions; does any other document or help text describing `reed attach` now disagree?"
---
Seed focus only; no round has been judged yet.
The decision record's parent addition is the answer key: no fix for `--help`, refuse positional words, one failing-first test row, and correct the trial report.
