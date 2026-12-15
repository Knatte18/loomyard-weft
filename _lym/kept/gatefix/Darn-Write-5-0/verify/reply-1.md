Both failures fixed and committed; `lym gate test --gate darn-guards` and `--gate darn-write` pass.

- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/dobbyengine/doc.go` is back to 1000 lines.
  I joined lines in the intake section without dropping a stated rule, except the sentence that the dobby's own line names an issue when the listing starts no agent.
- `TestCLIForm_EveryCommand`: the `lym board intake import` Long is under 2000 bytes.
  I shortened the vetting paragraph and dropped two sentences: the one telling the reader not to search for deleted local files, and the one saying the named files are deleted with their worktree.
  `internal/boardcli/doc.go` already holds the vetting contract.

Nothing left unfixed.
