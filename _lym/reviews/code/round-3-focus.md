---
round: 3
focus:
  - "File length: does the line count of internal/landingshed/finalize.go satisfy its entry in fileLengthRatchet in cmd/lym/filelength_test.go under PATTERN-file-length, with the entry equal to the count and no higher than before, and does any other production Go file the range grows, internal/landingshed/finalize_pr.go among them, stay within its own limit?"
  - "Any code moved out of internal/landingshed/finalize.go to shorten it, such as needsGitHubOnDisk and its doc comment into internal/landingshed/finalize_pr.go: is the move free of behaviour change, with imports and the doc comment still correct at both sites?"
  - "Change description: does the figure _lym/landing/summary.md gives for the file-length entry of internal/landingshed/finalize.go, and what it says was moved, match the diff?"
---
