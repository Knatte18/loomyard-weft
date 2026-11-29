```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to a decision, and each decision to the changes that build it (lens code-scope).

**Changes → decision**

| Change | Traces to |
|---|---|
| Takeover status-bytes test in `shedengine`, hermetic git in its `TestMain` | D5, D13 (card 1); `TestMain` forced |
| `fabriclayout.TakeoverEntry`, takeover decoder and status-lock seams, `fabriccli` adapters and tests, key-parity test, `shedengine/doc.go` line | D13 (card 2) |
| `JudgeTakeover`, `TakeoverSlugs`, `unpushedTransitionSlugs` returning raw trailers | D1/D3, board Delivers (card 3) |
| Shed-import cut in the takeover and status reads; callers in `adoptcli`, `pairteardown`, `loomcli` | D13, entry "Origin record readers return the tree path" (card 4); callers forced |
| Codec refusal in `coalesce.go` and `pushanchored.go` | D13 required seams (card 4); forced edit outside the concern's files |
| Shed tests moved to `shedengine`, fabric tests rewritten over opaque records | D12, D13 (card 4) |
| `PATTERN-run-fsm.md`, `docs/research/.../fabric-batten.md` | forced by the test moves |
| Takeover write as core rules | D2, D3, entry "carry D3 as core rules" (card 5) |
| Hand-over as core rules | same entry (card 6) |
| Integrate replay decisions and conflict text in core | D1, board Delivers (card 7) |
| Skip list, merge-in-only and discard rules; `remoteteardown.go` snapshot plumbing; `archive.go` removals | card 8 and the same entry; the removals and plumbing are forced |
| Merge reasons, record, freshness, sync, conclude checks, path mapping in core | card 9, D1 |
| Merge flows as core rules, unreachable `ErrUnmergeableState` arm of `MergeIn` removed | D3 (card 10) |
| Lifecycle and mid-merge rules | D3 (card 11) |
| `doc.go` paragraphs, `destroy.go` comment, `export_test.go` seams | forced |

No change is unrequested.

**Decisions → changes**

| Decision | Built by |
|---|---|
| D2, D3, D4 | cards 5, 6, 8, 10, 11 |
| D5 | card 1 test, kept mutation assertions |
| D6 | flow tables and seam tests, cards 5–11 |
| D7 | `TakeoverEntry` in the layout |
| D9, D11 | concern limited to part 4; "action list" wording |
| D12, D13 | cards 2 and 4 |
| Entry "push-retry-not-halt waits" | board only, no code owed |
| Entry "hubforge, boardkit and envkit keep their import sets" | held, no import-set change |
| Entry "secret-path refusal" | `Commit` is a later part |
| Entry "seams follow the sequential rule" | new seam-setting tests follow it; the `dobbyleftover` edit belongs to a later part |
| Entry "TakeOverRun, HandOverTips, DiscardTaskBranch carry D3" | cards 5, 6, 8 |
| Entry "Origin record readers return the tree path" | card 4 |
| Entry "The restructure cuts fabric's test code" | **not built**: the deletion and rule lists are in the commit messages, but the test code grew (finding 1) |

**Findings**

1. **BLOCKING · scope · `internal/fabriccore/mergeflow_test.go` (with the other new core test files).** Fabric's test code grows over the range instead of shrinking.
   - Evidence is `git diff --numstat 46cdb7038..HEAD` over `_test.go` files:

     | Package | Added | Removed |
     |---|---|---|
     | `internal/fabricengine` | 539 | 1641 |
     | `internal/fabriccore` | 1726 | 0 |
     | `internal/fabriccli` | 122 | 1 |

   - The net is **+745** lines across fabric, or +624 without `fabriccli`. The 502 lines added in `internal/shedengine` are not counted.
   - The entry "The restructure cuts fabric's test code" (`_lym/discussion/decision-record.md`, `## Decisions`) says every part shrinks the fabric test code it touches, and that "review raises a part whose test code grows or barely shrinks". The acceptance criteria repeat it.
   - The largest additions are `mergeflow_test.go` (537), `merge_test.go` (443) and `takeover_test.go` (280).
   - The fix is to cut duplicate or near-duplicate rows and tests until fabric's test total is below the base. The flow tables and seam tests the plan requires stay.

Outside my lens, one sentence: `ErrUnmergeableState` now has no production constructor, while `internal/mergeresolve/mergeresolve.go` still matches it and its comment says `MergeIn` raises it.

Tool calls: none.
