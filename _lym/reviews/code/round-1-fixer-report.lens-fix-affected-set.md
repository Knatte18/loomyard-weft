```yaml
lens: fix-affected-set
outcome: reported
```

**Task:** fix-affected-set check — rerun each set-premised finding's search and confirm the fix covers every member.

**Findings left unchecked:** none. F1, F2 and F3 were checked against the code already in context; F4, F5 and F6 were checked against the searches below.

- **F1:** the same-file, size and head checks each have a step that failed with that check removed.
- **F2:** the terminated guard, head growth and the constructor-less `Claude` are all covered.
- **F4:** `decodeTranscriptLines` is the only decoder that calls `ReadString`, and no other doc comment was left carrying the rationale.
- **F5:** `_lym/landing/summary.md` is the only place that states the unchanged-check cost for this change. The profile doc is exempt, as the review says.
- **F6:** the callers of `forEachTranscriptLine` are `audit.go:117`, `:310` and `:399`, all inside shuttle.

**Findings:**

- **LOW**
  - **Changed text:** `_lym/landing/summary.md`, "An unchanged transcript costs an open, a stat, a read of its first 256 bytes and a read that finds no new bytes", together with the F3 change in `sessionname.go` `latestTitle`.
  - **Summary:** for an unchanged transcript under 256 bytes, the head is now read twice per check, not once.
  - **Evidence:** `continuesIn` reads `len(scan.head)` bytes. The new `if len(scan.head) < transcriptHeadBytes` block then calls `ReadAt` again on every check while the kept head is short. The code replaced here (`len(scan.head) < min(transcriptHeadBytes, scan.offset)`) did not reread an unchanged short transcript. The effect is negligible, since a real transcript passes 256 bytes within its first lines.

**Tool calls:**

1. `git grep` for cost statements, plus `ls _lym/landing`: my context did not show whether other files state the unchanged-check cost (F5).
2. `git grep` for `forEachTranscriptLine`, `decodeTranscriptLines` and `bufio.Scanner` under `internal/shuttleengine`: my context showed only `audit.go` and `sessionname.go`, not other callers or rationale references (F4, F6).
