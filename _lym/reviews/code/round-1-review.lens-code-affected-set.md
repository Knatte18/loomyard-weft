```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I checked whether everything that reads, asserts or describes it is still right.

**Change → affected set, covered or not**

1. **`holdOrchReserve` now compares against `candidate.orchLimit` instead of `pacing.orchReserve`.**
   - All four production callers build their candidates through `orderCandidates`, so all of them get `orchLimit`: `accountrow.go:281`, `accountreserve.go:95`, `accountswitch.go:93`, `accountadmit.go:61`, plus `accountverbs.go:246`. Covered.
   - `accountpick_test.go:44-46` builds `pickCandidate` literals with no `orchLimit`, but `holdOrchReserve` never sees them. Covered.
   - The old reserve tests (`accountreserve_test.go:96`, `accountrow_test.go:127`) seed no orch samples, so the limit falls back to the key and their expectations still hold. Covered.
2. **The refusal text changed** from "past the reserve of N% kept…" to "past the N% that leaves the hub's orchs their reserve…".
   - No test or doc quotes the old text. Covered.
3. **`ShowAccounts` "orch reserve:" line.**
   - With no orch rate, the output is unchanged: the limit prints as 85 and the basis stays `keyName`. So `accountverbs_test.go:464` still holds.
   - The line for a measured rate has no test. That output is only read by a person, so the rubric asks for no test. Covered.
   - `docs/reference/claude-accounts.md:353` ("names the orch reserve that keeps it for them") is general enough to stay true. Covered.
4. **`claude.pacing.orch_reserve` changed meaning** (now the lowest limit, no longer the only rule).
   - Covered by the template comment, the `PacingConfig` doc, `doc.go`, `overview.md:576-578` and `claude-accounts.md:141-149`.
   - The key list at `claude-accounts.md:256` and `overview.md:583` needs no change.
   - The range check and its refusal (`pacing.go:86-87`, `config_test.go:257`) are unchanged and still valid.
   - PATTERN-config-layers says a meaning change ships a reinterpretation. Pacing is a machine-layer block and a reinterpretation touches no machine file, so no finding here; the holistic review has the final call.
   - PATTERN-config-key-names: every key named in the changed prose is written in full, and Go renders it with `keyName`. Covered.
5. **Prose describing the reserve outside the diff.**
   - `claude-accounts.md:237`, `accountrow.go:221` and `:271`, `accountreserve.go:74`, `accountswitch.go:31` and `accountadmit.go:43` all say "the orch reserve" or "their reserve" as a concept. That stays true under the new limit. Covered.
6. **Orch detection in `orchWeekRate`** (`launch.Kind == agentname.RoleOrch`).
   - Every other reader of the orch role uses `agentname.MatchesRole(role, agentname.RoleOrch)`: `scope.go:155`, `usersetup.go:107`, `creelengine/seam.go:180`, `beamcli/land.go:180`, `adoptcli/caller.go:66`. The diff does not. **Not covered: finding 1.**
7. **New import of `agentname` in `forecast.go`.**
   - PATTERN-code-conventions and PATTERN-agent-addressing require the named constant, and the diff uses it. Only the matching rule is wrong, which is finding 1.
8. **Commits and PATTERN declarations.**
   - The single commit (3a00b6f) has no `Pattern-Departure:` trailer, and nothing in the diff needs one.
   - This round declares no PATTERN changes, so there is nothing to check under that rubric bullet.

**Findings**

1. **MEDIUM, design.** `internal/shuttleengine/claudeengine/forecast.go:426`
   - **Problem:** `orchWeekRate` counts a launch as an orch only when its kind is exactly `orch`. A numbered orch strand (`orch-2` and up) records its role as its kind (`statusline.go:125-137`), so its share of the seven-day rise counts as nobody's. That understates the orchs' need and shrinks the reserve too far.
   - **Rule:** the repository's own rule for "is this an orch" is `agentname.MatchesRole(role, agentname.RoleOrch)` (`agentname.go:333-344`), and every other orch check in the repository uses it.
   - **Fix:** use `agentname.MatchesRole(launch.Kind, agentname.RoleOrch)`.
   - **Evidence:** `forecast.go:426`, `statusline.go:125-137`, `agentname.go:333-344`, and `scope.go:155` among the other uses.

2. **NIT, consistency.** `internal/shuttleengine/claudeengine/accountrow.go:221` and `:271`
   - **Problem:** the doc comments still say the pick passes an orch account over "past the orch reserve". In this package that phrase now reads as the key, but the hold now starts at the computed orch limit, which can be higher.
   - **Fix:** say "past its orch limit", as the changed comment in `pickorder.go` (`holdOrchReserve`) now does.
   - **Evidence:** `accountrow.go:221` and `:271`, against `pickorder.go:204-206` in the diff.

I created no throwaway repository.

Tool calls:
- One Bash read of `claude-accounts.md` lines 230-240 and 348-358, `accountrow.go` lines 216-224 and 268-274, and `accountverbs_test.go` lines 455-470. My context had their grep hits but not the surrounding text, which I needed to judge whether each was left wrong.
