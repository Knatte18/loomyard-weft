# Gate fix reply

Fixed both reported failures, in `cmd/lym/filelength_test.go`:

- the wrapped comment on `fileLengthFailures`;
- the wrapped comment on `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`.

Both now hold one sentence per line.
Only comments changed.

`lym gate test --gate darn-write` ran after the edit: tier1 passed 402 of 402 and guard tier0 passed 166 of 166.
Committed as `fix: break wrapped comments in the file-length guard at sentence boundaries`.

No failure was left.
