```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff's changes to the board entry's goal points and the added decisions.

**Decisions and what builds them**

Goal points (G) and `Added after Discussion` entries (A):

| Decision | Built by |
|---|---|
| G1 A task field names an origin branch, with or without a pull request | C1 |
| G2 Pair made over that branch through `OriginBranch`; no fork, no push | C3 |
| G3 The records branch is the hub's own | C3: forked from the hub's, but named after the author's branch (see F3) |
| G4 Nothing pushed to the author's branch; removal is local | C4, C5, C6 |
| G5 Slug is free; defaults to the last segment | C2 (`DefaultSlug`, `--slug`) |
| G6 The sampler's agent runs in the pair's own session | C2 (sampler recipe), C9 |
| G7 Takes a number or a branch, files and starts; title and description in the body | C2, C7 |
| G8 Perch off by default, a profile may turn it on; diff from the merge base with the default branch, against the body | C8, C2 (`--profile`) |
| G9 Dobby keeps the pair while the branch or the pull request stands, then removes it locally | C10, C5 |
| G10 No beam, a plain pair | C1 (a project carrying the fields is refused) |
| A1 The sampler task replaces the review pair; pair, record and window go | C9 |
| A2 The verb is `lym review`, `lym pr` goes; starts at once, ahead of the queue | C2, C7, C9; "at once" is partly unbuilt (see F2) |

No decision is wholly unbuilt.

**Changes and what they trace to**

| Change | Traces to |
|---|---|
| C1 Board fields `origin_branch` and `review_pull_request`: validation, replay, scope lock, upsert keys | G1, G10 |
| C2 `internal/reviewtask` and `internal/reviewcli` | G5, G7, A2. `--model` carries over from the old verb |
| C3 Batten create over `OriginBranch`, its refusals, the records fork, the `review` mark | G2, G3 |
| C4 Push skips in `PushPairAnchored`, `coalescePushSides`, `runpusher`, `TipsOnOrigin`, and the reconcile skip | G4 for the code side. The records side has no decision (F3) |
| C5 Local removal, and the cancel and cleanup guards | G4, G9 |
| C6 The `sampler.land` key, its three row gates and its seeding | The review's effect traces to G4. The general setting traces to none (F1) |
| C7 Dobby start ahead of the queue and past both caps | A2 |
| C7b A review takes no slot for its whole run | None (F4) |
| C8 Merge base with origin's default branch, and its fetch | G8 |
| C9 Removal of `prcli`, `prreview`, the record, the orphan notice and their tests | A1, A2 |
| C10 `TaskStands`, the Level seam, `landedPairStays`, the session's `SubjectGone` | G9. `SubjectGone` is forced, since a live session would outlast the branch |
| C11 README, overview, PATTERN text, ratchet numbers, new files for moved functions, the rejoined comment in `boardcli/cli.go` | Forced by the changes above and the length caps |

**Findings**

**F1. MEDIUM, scope. `internal/samplerengine/config.go:35-49`, `internal/samplerengine/template.yaml:3`**
- **Summary:** `sampler.land` ships as a setting open to the hub, profiles and any task's `run_settings`, though the answer key only needs a review to land nothing.
- **Effect:** An ordinary sampler task with `land: false` skips Finalize and still ends done. Batten's teardown then runs with `Landed: true` and `Remote: true`. That marks the entry done and asks for the task branch's removal on origin, although the work never reached the parent.
- **Evidence:** `internal/samplerengine/config.go:40-49`; `contracts/recipes/sampler-recipe.yaml:254,269,283`; `internal/battencli/wire.go:429-435`.
- **Fix:** Tie the gate to the review itself, or refuse `sampler.land: false` on a task with no `origin_branch`.

**F2. LOW, scope. `internal/dobbyengine/starts.go:185-193`**
- **Summary:** A2 says the review starts at once, but an open front task drops every review from the candidates until that task's run ends.
- **Effect:** The verb's help promises an immediate start with no exception, and its output does not say the review is held. Only the change description names the hold.
- **Evidence:** `internal/dobbyengine/starts.go:187-189`, where `readyReviews` runs only in the else branch; `internal/reviewcli/cli.go:38-39`.
- **Fix:** Put ready reviews ahead of an open front task, or name the hold in the help.

**F3. LOW, decision. `internal/fabricengine/coalesce.go:151-154`, `internal/fabricengine/pushanchored.go:237-241`**
- **Summary:** The answer key bars pushes to the author's code branch only; the diff also never pushes the review's records.
- **Effect:** A review's records exist on one machine alone, and another machine cannot adopt the review. The cause is the records branch taking the author's branch name, although G3 calls that branch the hub's own.
- **Evidence:** `internal/fabricengine/add.go:303-316`, where the records branch is `RecordsBranchName(codeBranch)`; `_lym/landing/summary.md`, "The records branch is not pushed either".
- **Fix:** Keep the behaviour and defer it to the run's parent, since a hub-own records name would be a design change.

**F4. LOW, scope. `internal/battencli/dobbyreads.go:542-545`, `internal/dobbyengine/starts.go:258-260`**
- **Summary:** A2 licenses starting past the caps, but no decision asks that a review hold no slot for its whole run.
- **Effect:** Any number of open reviews run beyond `beam.max_runs` and `beam.hub_max_runs`. The front-task precedent starts past the caps and still counts, so the exemption is not forced.
- **Evidence:** `internal/battencli/dobbyreads.go:544`; `internal/dobbyengine/starts.go:200,258`.
- **Fix:** Count a started review as a front task is counted, or have the parent confirm the exemption.

Tool calls: none. Throwaway repositories: none.
