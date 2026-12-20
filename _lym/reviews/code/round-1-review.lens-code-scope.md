```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the decision that asks for it.

**Per change**

| Change (commits) | Traces to |
|---|---|
| Six-package cost and line measurement before and after, plus the ledger (1, 33) | D6; the added entry "Test-cut ledger" |
| `loomcli` shared receivers and writers, `receivers_helper_test.go` (1) | D3, D1 |
| `loomcli` `tier0` folds: decision verbs, driver and bootstrap, wiring, verbs and predicates (2–5) | D1, D4, D5 |
| `prreview_mail` and `notifystamp` folded into `TestNoticeFamily_OverAPairHub` (6) | D4 |
| Stencil-pin and origin-heal steps in the bad-reed flow; resume flow trimmed; refusal words dropped (7) | D4, D2 |
| `runpusher`'s settle rules dropped from the parent-push flow (8) | D5 |
| `loomcli` deletions; `builderCallCap` lowered from 230 to 222 (9) | D5, D4; the added deletion-by-report entries |
| `planglyph` rig (10) | D3 |
| `gitquery.go`, `delta.go`, `repo.go`, `TestGitQueryError` (11) | D2 |
| `planglyph` real-git flow and hostile-git test (12) | D4 |
| `planglyph` deletions (13) | D5; the added entries |
| `planparser` rig, findings table, rewrites table, deletions (14–17) | D3, D4, D5; the added entries |
| `loomrecipe` rig, variants table, rules table, three shed flows, deletions (18–22) | D3, D4, D5; the added entries |
| `loomengine` rig, config and seat/arbiter tables, deletions (23–26) | D3, D4, D5; the added entries |
| `burlerengine` rig and `export_test.go` (27) | D3 |
| `conclude.go`, `review.go`, `fix.go`, `TestConcludeHalf` (28) | D2 |
| `burlerengine` engine flow, prompt table, records table, deletions (29–32) | D4, D5; the added entries |
| Comment rewraps (the two `fix:` commits) | Forced by the changes above |
| `cmd/lym/pathrules_test.go` comment and the two `docs/research/no-fake-other-modules/` files | D8 |

**Per decision**

| Decision | Built by |
|---|---|
| D1 | Every package batch; the ledger shows fewer test lines and tests in all six |
| D2 | Commits 11 and 28; no `loomcli` production change, as the decision says |
| D3 | The rig cards (1, 10, 14, 18, 23, 27) |
| D4 | Cards 6, 7, 9, 12, 15, 16, 19–21, 24, 25, 29–31 |
| D5 | The fold cards and the six deletion cards (9, 13, 17, 22, 26, 32) |
| D6 | Cards 1 and 33 and the ledger entry. The change description is not in the tree yet (`_lym/landing/` is absent) |
| D8 | The docs and `cmd/lym` edits above |
| Added: deletion by report, one card per package | Cards 9, 13, 17, 22, 26, 32 |
| Added: `tier0,tier1` tags, evidence checked by hand, card order | The same cards, with rig first and deletion last in each batch |
| Added: per-task tier tags and scratch file | Process only; no report file is committed |
| Added: test-cut ledger | Card 33 |

The only non-test files the diff changes under `internal/` are the two rule moves (`conclude.go`, `review.go`, `fix.go`, `gitquery.go`, `delta.go`, `repo.go`). No test kit, `testdata` or `internal/loomcore` file changes.

**Findings:** none. Every change traces to a decision or is forced by one, and every decision has a change that builds it. Whether each decision is built completely and correctly belongs to the other lenses.

Tool calls (2):
- `git diff --name-status` and the added `func Test` lines: the manifest had no list of added, deleted and production files.
- `planglyph`'s `tier1` tests and the `cmd/` and `docs/` diff: the manifest had not read those hunks.
