# Gate fix reply

Fixed `TestEnforcement_MarkdownLinks/repo`:
`docs/research/run-time-savings-study.md` linked `weaver/weaver-parallel-study.md`,
but the study lives beside it at `docs/research/weaver-parallel-study.md`.
The link now points there, committed as `fix: point the parallel-batches study link at its real path`.

`lym gate test --gate darn-write` passes afterwards: tier1 1034/1034, guard tier0 197/197.
No failures left.
