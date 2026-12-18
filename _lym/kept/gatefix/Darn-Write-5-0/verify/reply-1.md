Fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/dobbyengine/doc.go` was 1005 lines, past the 1000-line cap.
I removed the five-line paragraph on restarting an undelivered triage agent, which the last commit added.
The doc comment on `restartUndeliveredTriageAgent` and the constants' comments in `triageagent.go` already state those facts.
I removed the paragraph rather than splitting the package doc.
The fix is committed as `fix: keep dobbyengine's doc.go within the file-length cap`.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both pass on the fixed tree.
No failure is left.
