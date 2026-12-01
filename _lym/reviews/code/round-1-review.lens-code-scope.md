```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's hunks to the decision record's decisions, and each decision to the changes that build it (lens code-scope).

**Changes → decision**

| Change (card) | Traces to |
|---|---|
| Trailer and correspondence rules to the core, callers retargeted, three engine test files deleted (1) | D2, D5, D6, cut-tests entry. The retargets in `codetipsettle.go`, `pull.go` and `remove.go` are forced |
| `Commit` as a core flow, secret hits as a pre-lock fact, `weftCommitPathspec` removed (2) | D2–D4, secret-path entry. `warpclean.go` and `commitweftpaths.go` retargets are forced |
| Anchor marker, stop, target and move-record rules (3) | D2, D5, D6, cut-tests entry |
| Anchor change flow, `weftLockFail` seam, new test row (4) | D3, D4, D6 |
| Records layout and probe rules, `cloneflow.go` retarget, refnames test deleted (5) | D2, D5, D6, cut-tests entry |
| Records reads, set-aside and position rules, test rows dropped (6) | D2, D6, cut-tests entry |
| Test imports above fabric dropped, codec test moved to `fabriccli` (7) | D12, D13 |
| Live-state matrix at one anchor, duplicate subtest and alias removed, doc comments (8) | cut-tests entry |
| `scankit` helpers and the two import guards (9) | D12, D13 |
| `PATTERN.md`, two background files, `testOnlyCodeAllowed` comment (10) | D9, D11, and the declared PATTERN changes |
| Remeasure doc and its index line (11) | D10 |
| `doc.go` paragraphs | forced by the moves |

I found no unrequested change.

**Decisions → changes**

| Decision | Built by |
|---|---|
| D2 | cards 1–6 |
| D3 | cards 2 and 4; the `anchormove` rules are not built (finding 1) |
| D4 | cards 2 and 4 |
| D5 | cards 1–6 |
| D6 | cards 1–6 |
| D7 | no layout retarget needed in this part (earlier parts) |
| D9 | card order, card 10 |
| D10 | card 11, partly (finding 2) |
| D11 | card 10 and the new prose |
| D12 | cards 7 and 9 |
| D13 | cards 7 and 9 |
| Added: push-retry-not-halt waits | board dependency only, no code asked |
| Added: hubforge and kits keep import sets | nothing to build; the diff leaves them alone |
| Added: secret-path fact | card 2 |
| Added: process-installed seams | no change in this part (earlier parts) |
| Added: restructure cuts test code | card 8 and the deletions in cards 1–6, but the part's test code grows (finding 3) |

**Findings**

1. **BLOCKING, class `scope`**: `internal/fabricengine/anchormove.go:59` (`moveWeftContent`, `requireAbsent`).
   - **Defect:** none of `anchormove`'s rules moved to `internal/fabriccore`, although the board entry's Delivers line (the record's `## Goal`) names `anchormove`.
   - **Rules still in the engine:**
     - which wired names move (`.lym` is skipped)
     - tracked versus staged-only deletion, which decides the commit pathspec
     - the occupied-destination refusal and its wording
     - the move's commit message
   - **How it runs:** the anchor flow runs all of this as one opaque `ActionWeftContentMove` runner (`anchorchange.go:540-544`) that reads git and decides inside the executor. D3 says no mid-flow read stays inside the executor. `PATTERN-fabric-core`, declared and added by this diff, says rules live only in `fabriccore`.
   - **Evidence:** the range's only hunk in `anchormove.go` is the `weftLockFail` field, and the core has no `anchormove` rule or row. `moveWeftContent` is also called from `addanchor.go:91`.
   - **Plan:** card 4 keeps "the engine's existing code" for this action.

2. **MEDIUM, class `design`**: `docs/research/speed/fabric-core-remeasure-2026-12-01.md:14`.
   - **Defect:** D10 and card 11 ask for a measure of the final tree. The doc measures `67f6a9c60` and calls it "the final code of the restructure".
   - **What came later:** cards 6–9 follow it in the range. They move more rules, change fabric tests and imports, run the live-state matrix at one anchor, and add the two guards to `internal/fabriccore`'s tests. Card 9 estimates the guards add about 4 s, against the doc's 0.13 s.
   - **Effect:** the times, fixture counts, test lines and gate scope do not describe HEAD.
   - **Evidence:** `git log` over the range puts `857ea707d` (the doc) before `26fecb91e`, `868a680d5`, `427e6ebf9` and `955e50286`.

3. **MEDIUM, class `scope`**: `internal/fabriccore` tests, taken with the part's whole test diff.
   - **Defect:** the added entry "The restructure cuts fabric's test code" asks every part to shrink the fabric test code it touches, and says review raises a part whose test code grows.
   - **Measured over `a9753bf02..HEAD`** (`*_test.go` and `internal/testkit`): +1760 / −1041, a net growth of 719 lines.

   | Area | Added | Removed |
   |---|---|---|
   | `internal/fabriccore` | 1333 | 0 |
   | `internal/fabricengine` | 264 | 1040 |
   | `internal/testkit` | 115 | 0 |
   | `internal/fabriccli` | 47 | 0 |
   | `cmd/lym` | 1 | 1 |

   - **Also:** the entry's Delivers line asks for `export_test.go` to be reduced. This diff removes four aliases there but adds `commitWeftOnlyForTest`, `CommitSnapshotForTest`, `AnchorApplySnapshotForTest` and `SetAnchorWeftLockFailForTest`.
   - **Chain total:** the remeasure doc itself reports fabric's test lines up by 2,101.

**Tool calls**
1. `git log` with commit bodies over the range: the rubric asks for the messages and trailers, and the context had only the subjects.
2. `git diff --numstat` for test files, `--stat` since `67f6a9c60`, and the `testOnlyCodeAllowed` entries: needed for test growth, the post-measure changes and the board's allowance close-out (no chain entry seen), none of which the context held.
3. The rest of `anchormove.go` and the callers of `moveWeftContent`: the context had only lines 51–119, and the diff showed only the seam field.
