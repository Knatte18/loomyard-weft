```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff to the two goal points of the board entry; the record holds no `Added after Discussion` entry.

**Decisions**
- **G1a:** `ready` accepts a parent whose only extra commits are the pull request's merge or squash commit, or whose combined tree equals the beam's head. It never asks for an empty merge-in.
- **G1b:** the landing that follows lands without another merge.
- **G2:** once the recorded pull request is merged, lym detects it, records the landing, removes the pair and marks the project done, with no `ready`.

**Changes and what they trace to**

| # | Change | Traces to |
|---|---|---|
| 1 | `ParentUnmerged` also accepts a tip that `HoldsWork` finds adds nothing (`deps.go:490`, comments in `land.go` and `landrules.go`) | G1a |
| 2 | `judgeParentMerged` passes any parent once the pull request is merged with every beam commit (`land.go:414-420`) | G2. It is wider than G1a's "only commits beyond the beam", but the dobby runs the same sequence and would refuse a merged beam whose parent moved on. |
| 3 | `landMergedBeam` with a recorded merged pull request (`finalize_mergedbeam.go`, call in `finalize.go:373`) | G1b, G2 |
| 4 | `upstreamEqualsBeam`, equal tree with no pull request recorded | G1b |
| 5 | `mergedHoldsTask` extracted from `recordedBeamLanding` | forced by 3, which shares the check; behaviour kept |
| 6 | `askLanding`, `mergedWithEveryCommit` and the unflagged branch of `beamLandReading` | G2 |
| 7 | `mergeWatch`, one reading a minute | forced by 6, since the dobby's tick is shorter than GitHub should be asked |
| 8 | `beamLandReading` moved to `dobbybeamland.go`, ratchet 1106 to 1051 | forced by 6: `dobbydeps.go` stood at its ratchet, so it could not grow |
| 9 | Dobby notices reworded, with the comments in `dobbyengine` `doc.go`, `land.go` and `loop.go` | forced by 6 |
| 10 | Help text, `doc.go` files, `role-beams.md`, `overview.md`, `PATTERN-landing.md`, `PATTERN-github-auth.md` | forced by 1 to 6 |
| 11 | Two true facts cut from `lym beam ready --help` | no decision; see finding 1 |
| 12 | Tests: `deps_integration_test.go`, `land_test.go`, `finalize_pr_test.go` | forced by 1 to 7 |

**Decisions and what builds them**
- **G1a:** changes 1 and 2.
- **G1b:** changes 3 and 4. A local parent that already holds the work goes through the existing held path.
- **G2:** changes 2, 3, 6 and 7. Pair removal and the done mark come from the existing `pushParent` and Beam-Down path once the landing is asked for.
- A pull request merged without some beam commit stays with the orch. That narrows G2's "once merged", but landing it would drop work, and the change description states it. I raise no finding.

No decision is left unbuilt.

**Findings**

1. **LOW, scope**, `internal/beamcli/cli.go:856-859`.
   - **Summary:** the diff drops a still-true behaviour from the `ready` help that neither goal point asks to change: under `review`, a beam with no commit beyond its parent, or with no pull request possible on its origin, lands with none.
   - **Evidence:** `openForReview` still does this at `internal/beamcli/land.go:300-302`.
   - **Cause:** commit `7d976a691` made the cut to stay under the 2000-byte help cap (`cmd/lym/clitree_test.go:169`).
   - **Remaining text:** `doc.go` still states it, so only the help reader loses it.
   - **Fix:** shorten other wording and restore the sentence in brief.
   - The other cut, which named what ends the record, changes nothing the reader does, so I do not raise it.

**Tool calls**
- One: a search for the help length cap, plus `git show 7d976a691` on `cli.go`. My context had the commit's message but neither the cap nor that commit's own diff.

I created no throwaway repository.
