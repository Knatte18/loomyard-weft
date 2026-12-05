```yaml
lens: code-affected-set
outcome: reported
```

I reviewed under the code-affected-set lens: what the diff's changes leave wrong outside the lines it touches. The lens produced one finding.

**What each change affects, and whether the diff covers it**

1. **`checkParkChanges` now lets an orch strand through** (`internal/boardengine/park.go:57`).
   - Callers: only `board.go:227`, inside the write critical section, which every board write path already reaches. No signature change. Covered.
   - Helper `isOperatorOrOrchSession` (`taskguard.go:21`): already used by `queue.go:128`. Its meaning is unchanged. Covered.
   - Tests: `TestParkGuards` rows were updated. `triageguard_test.go:46,154` seeds a park as the operator and asserts the triage promote refusal, which this change does not touch. Covered.
   - Docs and texts that say who parks:
     - Updated by the diff: `boardengine/doc.go`, `boardcli/doc.go:26`, `plugins/ly/skills/board/SKILL.md:34`, `orch-role.md:449-451`, `role-autonomy.md:206`. Covered.
     - Not updated: the `Parked` field comment at `internal/boardengine/task.go:92-94` still says "only the operator sets or clears it". Not covered: finding 1.
     - Neutral: the `boardcli/cli.go:745` upsert help says nothing about who parks, and `dobbyengine/starts.go:58` says "the operator's reason". Both are still true.
   - PATTERN: no entry or `pattern/` background file states who parks; the only park mentions, in `PATTERN-run-fsm.md` and `docs/overview.md`, are about run and driver parks. No declared PATTERN changes for this round. Nothing to land.
2. **`parkChangeRefusal` message text changed** (`park.go:86-90`).
   - A repo-wide search for "cannot park entry" and "only the operator parks" finds no other assertion or fixture. Tests assert only the strand name and slug. Covered.
   - The way forward is still named, as `PATTERN-refusal-way-forward` asks. Covered.
3. **`checkParkedReleases` message text changed** (`park.go:96`ff).
   - Asserted only by `park_test.go:114,117,122,125`, through substrings the new text still holds, such as `task "solo" is parked: needs a probe`, the lift command and `"slug":"area"`. No other reader of "until the operator lifts" exists; the `hibernateengine/watch.go:71` hit is an unrelated hibernate text. Covered.
4. **Commit message** c2048dabd.
   - No `Pattern-Departure:` or `Loosened-Check:` trailer.
   - The `Root-Cause:` trailer names the empty-strand-only gate in `checkParkChanges`, which is the line the diff changes. Covered.

**Findings**

1. MEDIUM, consistency, `internal/boardengine/task.go:94`: the `Parked` field's doc comment still says "only the operator sets or clears it". Since the diff, an orch strand sets and clears it too, on the operator's word. The focus directive names this site. Evidence: `internal/boardengine/task.go:92-94`, against the new guard at `internal/boardengine/park.go:58`. Fix: say the operator, or an orch on the operator's word, sets or clears it.

**Tool calls**
- A grep for park wording tied to "operator" across Go, md and yaml, to find docs and comments the manifest's grep pattern missed.
- A grep for the changed message strings and function names, `pattern/` mentions of parks, and the park rows in `triageguard_test.go`, to find assertions on the changed messages and PATTERN coverage.
- A grep of the park mentions in `pattern/PATTERN-run-fsm.md` and `docs/overview.md`, to check whether those files describe this guard.

I created no throwaway repositories.
