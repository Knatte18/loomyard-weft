---
verdict: APPROVED
findings:
  - id: F1
    severity: NIT
    class: consistency
    origin: handler
    location: internal/hubview/doc.go:74
    summary: "The package doc narrates the removed board server (\"as the board's own server let it\"), an edit-history remark the comment rules forbid."
    fix: "In internal/hubview/doc.go line 74, drop the clause \", as the board's own server let it\" so the sentence ends after \"as the operator\"."
---

### [NIT] Package doc refers to the removed board server

**Location:** internal/hubview/doc.go:74
**Issue:** The sentence "A holder of the token can therefore change any board entry as the operator, as the board's own server let it." compares the code to a server this diff deletes.
It states history, not what the package does or why, and the code-quality comment rules prohibit edit-history comments.

## Rejected

- Lens code-affected-set F1 (README.md:127 stale): the row reads "Open the board as a page in your browser", which stays true when the page is the hub view's Board layout, so no statement is wrong.
- Lens code-scope F1 (`ViewProject` fields): the lens itself reports it as traced to card 1 and not a defect.
- Test-economy suspicion on exact-markup assertions in `board_test.go` and `cost_test.go`: the assertions pin the README's column sets and the D14 `<title>` tooltips the record asks for, so they hold what the decisions require, not static prose.

## Holistic notes

- Every declared PATTERN change lands in `PATTERN.md` with the declared text, and `pattern/PATTERN-hub-view.md` names a test for each clause.
- The revision check runs in `Board.boardCriticalSection` under the write lock (`internal/boardengine/board.go:189`), which every write kind passes through, queue move included.
- No reference to `internal/boardserve`, `lym board serve` or the served mode remains outside historical research reports; `runproc` keeps `RoleBoardServer`.
