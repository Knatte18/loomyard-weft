```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: checked what each change in the diff forces outside its own lines (callers, tests, docs, the config template and PATTERN entries). Four findings: two BLOCKING, one MEDIUM, one LOW.

**Per change, the set found:**

1. **`merge-in` leaves `beamsetting.PullRequestValues`.**
   - Covered:
     - Production readers: `dobbyengine/config.go:313`, `boardengine/store.go:663` (refusal text derives from the function), `dobbyengine/reinterpret.go:114`.
     - Tests: `config_test`, `tasksetting_test`, `runsettings_test`, `reinterpret_test`, `carry_test`, `finalize_queue_integration_test`.
     - Docs: `beamcli/doc.go`, `landingshed/doc.go`, the `finalize_pr.go` refusal text.
   - Not covered: the shipped config template `internal/dobbyengine/template.yaml:6` still offers `merge-in` as a value (finding 3).
2. **The merge task is marked in `hubgeom` and `LookupPullRequest` answers `merge-in` for it.**
   - Covered: `mergeparent.go` no longer writes the setting, `mergeparent_test`, the `beamcli/doc.go` merge-parent paragraph, the `merge-parent` long help in `cli.go`, the `ResolvePullRequest` doc.
   - `pattern/PATTERN-landing.md:44` ("A task whose `beam.pull_request` is `merge-in` is a no under every rule") still holds.
   - No import-allowlist test pins `hubgeom`, so the new `darnengine` import breaks no rule.
3. **New reinterpretation `beam-pull-request-merge-in`.** Covered: `configreg.go` registration and the `configreg_test` ID list. PATTERN-config-layers asks a meaning change to ship a reinterpretation, and this one does.
4. **Legacy carry skips `merge-in`.** Covered: `reinterpret_test` (`TestCarryBeamTaskSettings`) and `hubreconcile/carry_test`.
5. **`lym beam ready` opens or updates the beam's pull request under `review`.**
   - Covered: help in `cli.go`, `doc.go`, `role-beams.md`, `docs/overview.md:869`.
   - Not covered: PATTERN-github-auth still names only PR-Review, Finalize, `lym beam pr` and pair teardown as openers of a pull request (finding 1).
6. **The dobby's review wait, ended by `lym beam land`.**
   - Covered: `land` help, `doc.go`, `role-beams.md`, `role-autonomy.md`, the `dobbyengine` doc and `LandState`.
   - Not covered:
     - `pattern/PATTERN-landing.md:46-48` lists the ways a review ends and lacks `lym beam land` (finding 2).
     - `docs/overview.md:869` still describes `lym beam land` without saying it ends a review (finding 4).
     - `landingshed/pullrequestmode.go` and `landingshed/doc.go:8` still say a beam lands "with no review" (finding 4).
7. **Commit trailers.**
   - 4b3d133's Root-Cause names the value list, which the diff removes from. It holds.
   - 6e15430's Root-Cause names the landing step asking at once. The diff adds the wait, so it holds.
   - No commit carries a `Pattern-Departure:` trailer.
8. **Declared PATTERN changes.** None are declared in the directive, so there is nothing to check landed.

**Findings:**

1. **BLOCKING · `decision` · `internal/beamcli/land.go` (`openForReview`)**
   - PATTERN-github-auth says only PR-Review, Finalize, `lym beam pr` and pair teardown open, reopen, merge or close a pull request.
   - `lym beam ready` now opens one (`prOpen` → `side.API.Create`) and pushes and edits one (`prUpdate`).
   - No commit carries a `Pattern-Departure:` trailer and no PATTERN change is declared.
   - The board entry asks `ready` to open the pull request, so the constraint conflicts with the answer key. The constraint wins, and the ruling belongs to the parent: amend the entry, or drop the open from `ready`.
   - Evidence: `PATTERN.md:29`; `internal/beamcli/land.go` `openForReview`; `internal/beamcli/pr.go:49-110`.
2. **BLOCKING · `design` · `internal/beamcli/land.go` (`land`)**
   - PATTERN-landing says a review ends only on the operator's word. Its background lists the ways a review ends: an approval, a merge, or `lym loom pr-continue`, and that verb refuses every other lym agent session.
   - The diff makes `lym beam land` end a beam's review, but `land` refuses no agent session, so any agent can end the review.
   - `pattern/PATTERN-landing.md` is not updated to name the new way, either.
   - Evidence: `pattern/PATTERN-landing.md:46-48`; `internal/loomcli/prcontinue.go:36`; `internal/beamcli/cli.go:926` and `land.go` `land` (no session refusal).
3. **MEDIUM · `consistency` · `internal/dobbyengine/template.yaml:6`**
   - The shipped template comment for `pull_request` still offers "or merge-in (none, a true merge keeping the merged commit)" as a value, which every layer now refuses.
   - Evidence: `internal/dobbyengine/template.yaml:6`.
4. **LOW · `consistency` · `internal/landingshed/pullrequestmode.go` (`ResolvePullRequest` doc)**
   - The diff edits this doc comment but keeps "A beam always lands by squash on GitHub with no review."
   - Under `review` a beam now waits for the operator's approval before it lands.
   - The same claim stands at `internal/landingshed/doc.go:8`.
   - The `lym beam land` text in `docs/overview.md:869` is likewise not updated to say the verb ends the review.
   - Evidence: `internal/landingshed/pullrequestmode.go:79-80`; `docs/overview.md:869`.

**Tool calls:**
1. Searched docs, `pattern/`, `contracts/`, the template and stencils for `merge-in` and for "with no review" claims, since the manifest held no read of the docs or the template.
2. Searched `docs/overview.md`, the orch role files and `pattern/` for `pull_request` mentions, `PullRequestValues` readers and `beam land` mentions, to find stale descriptions.
3. Read `docs/overview.md:1438-1446` and searched value listings that still include `merge-in`, to confirm the template line.

I created no throwaway repository.
