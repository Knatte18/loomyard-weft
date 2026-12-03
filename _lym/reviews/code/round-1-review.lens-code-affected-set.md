```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, find what reads or describes it and report any member the diff leaves wrong.

**Per change, the affected set and whether it is covered**

1. **Triage line wording** (`internal/dobbyengine/triage.go` `triageLine`)
   - Covered: `triageLinePrefix` itself (`intake.go:26`) is unchanged.
   - Covered: the tests in `intake_test.go:242-339` match on the prefix and on the listed items (`Contains` / `HasSuffix "new"`), never on the old `bug notes for triage:` text.
   - Covered: the `doc.go` triage bullet and `docs/overview.md:929` are updated. `docs/overview.md:306` ("lists bug notes for triage") describes what the package does, not the line's text, so it still holds.
   - Covered: `role-autonomy.md:148,153` keys on `[dobby triage]`, which is unchanged.
   - Nothing else matches the old text.

2. **`released` added to `slackKindPhrases`** (`internal/creelengine/slackpost.go`)
   - Covered: `openingSlug` and the `TestOpeningSlug` row.
   - Covered: `role-autonomy.md` Reaching Slack.
   - Covered: `internal/reportengine/digest.go:21` `operatorWaits` correctly leaves `released` out, because a released line waits on nobody. The `reportcli/digest.go:46` help text stays correct for the same reason.
   - Not covered: `internal/slackengine/severemention.go:14-28` declares every other operator-post phrase as a named constant (`HeldPhrase`, `MergeReadyPhrase`, and so on). The diff adds `released` only as a literal in creelengine and declares no `ReleasedPhrase` (finding 3).
   - Shadowing: `held` and `released` are distinct first words, and every phrase is matched against the leading words in full, so neither can shadow the other.

3. **Full-autonomy exception** (`board-policy.md`, `role-autonomy.md`)
   - Covered: `orch-role.md:502-505` already defers to `role-autonomy.md`.
   - Covered: `glossary.md:11` already carries the exception.
   - Not covered: `board-policy.md:14` and `board-policy.md:25-26` (finding 1).
   - Not covered: `heddleengine/target.go:46-48` `boardPolicySkillDescription` (finding 2).

4. **Host pin in both darn make-change fragments**
   - Covered: only these two stencils hold the measurement-call step (grep for `no subagent runs them`).
   - Covered: the `spec_test.go` constants and both `TestDarnSpec` rows are updated.

5. **Commit messages and PATTERN**
   - No `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailers.
   - The directive declares no PATTERN changes, so nothing is owed there.

**Findings**

1. **MEDIUM** · consistency · `internal/heddleengine/board-policy.md:14` and `:25-26`
   - Summary: two Notes rules still say only the operator bundles notes and changes the board, with no exception for full autonomy. They contradict the exception the diff tightens in the Tasks section, the same way the go-ahead rule did before the diff scoped it with "Outside that exception".
   - Evidence: board-policy.md:14 reads "Notes are bundled only when the operator promotes them into a task." Lines 25-26 read "Triage drafts stay off the board … change the board only after the operator decides." The orch's full-autonomy triage merges and promotes notes on the board with no operator decision (role-autonomy.md:158-167).

2. **LOW** · consistency · `internal/heddleengine/target.go:46-48`
   - Summary: `boardPolicySkillDescription`, which the session's skill listing shows, still sums up the policy as "propose bundles and wait for approval, release only on a named go-ahead". It does not mention the full-autonomy release exception the policy now spells out.
   - Evidence: target.go:47.

3. **LOW** · consistency · `internal/creelengine/slackpost.go:23`
   - Summary: the new kind phrase `released` exists only as a literal in creelengine. Its siblings are named constants in slackengine. PATTERN-code-conventions asks that a name that can go stale be one named constant, so if the orch's wording and the parser drift apart, nothing ties them together.
   - Evidence: `internal/slackengine/severemention.go:14-28` declares `HeldPhrase`, `MergeReadyPhrase` and the others; it has no `ReleasedPhrase`.

**Tool calls**

1. Grep for `merge ready` / `split ready` plus `reportcli/digest.go` — to find other places that list the operator-post kinds; the manifest had none.
2. Grep for unscoped operator-only rules and for readers of `KindSlackPost` — to check board-policy's other rules and to find the consumers of the Slack post event.
3. Read `reportengine/digest.go` and `slackengine/severemention.go` — the two readers of operator phrases that call 2 turned up.

I created no throwaway repositories.
