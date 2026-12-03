---
round: 1
focus:
  - "cmd/lym/filelength_test.go: does the guard count lines the way the entry's `wc -l` figures do, and does it cover exactly the production Go files under `internal/` and `cmd/` (tracked files only, test files excluded, no generated or vendored files wrongly included)?"
  - "cmd/lym/filelength_test.go ratchet list: does each listed file's recorded length equal its current length, so none passes by slack? Are all files over the cap listed, and none under it?"
  - "cmd/lym/filelength_test.go ratchet rules: a listed file that grows fails, a listed file that shrinks below its entry fails until the entry is lowered, a file that shrinks under the cap must leave the list, and a new or under-cap file may not pass 1000. Does each failure message tell the author what to do?"
  - "pattern/PATTERN-file-length.md and PATTERN.md: does the new entry state the rule the guard enforces, follow the format of the neighbouring pattern entries, and avoid naming tooling or pinning perishable counts?"
  - "Scope: the entry asks for the check alone and no file split; does the diff touch anything beyond the guard, the pattern doc and its index line?"
  - "Test economy: does the guard's test code add per-case tests beyond one broad check?"
---

The diff is small: a test-based guard, a pattern doc and an index line.
Focus is on guard correctness against the entry's rules and on the ratchet list matching reality.
