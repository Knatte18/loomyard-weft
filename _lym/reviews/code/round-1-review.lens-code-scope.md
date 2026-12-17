```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the board entry's goal points (lens code-scope). The record has no `Added after Discussion` entries and no rulings, so the goal text alone is the measure.

**Changes, and the decision each traces to**

| Change | Traces to |
|---|---|
| C1 `board-entry-types-spec.md`, with its `specs.go` registration and registry tests | D1, D2, D6 |
| C2 `lym board entry-types` (`picklists.go`, `boardcli/doc.go`) | D7 |
| C3 move of `labels` and `profiles` into `picklists.go`, with the lower file-length ratchet | forced by C2 (a ratcheted file may only shrink) |
| C4 `motif_reason` field, check, replay row, upsert key, help and docs, and `TestMotifReasonGuard` | D5 |
| C5 edits to `sketch_test.go` and `triageguard_test.go` | forced by C4 |
| C6 `board-policy.md` sections cut to a pointer; `SKILL.md` pointer | D4, D6, D8 |
| C7 raddle stencil pointer | D4, D8 |
| C8 triage prompt, triage mail and `role-triage.md` pointing at the entry-type set | D4, D8 (only their entry-type lines) |
| C9 `beam-triage-spec.md`, `lym beam triage-rules`, and the general triage procedure moved out of the three texts | **none** (finding 2) |
| C10 `internal/specverb` and its overview line | serves C2; made a shared package only for C9 |
| C11 `PATTERN.md`, `PATTERN-stencil-ownership.md` | **none**, part of C9's reusable pattern (finding 2) |
| C12 `placement-rules.md` | forced by C6, since the old line named `board-policy` as the home of recipe, profile and bundle rules; its triage half belongs to C9 |

**Decisions, and what builds each**

- D1, what each type becomes: C1.
- D2, profiles and bundling in the set: C1.
- D3, every named reader reads the set:
  - The orch, board sessions and the triage agent are covered by C6 and C8.
  - Raddle is covered by C7, and the autonomy module by C8.
  - Intake gets only the `ly:board` pointer line its role loads.
  - Run agents have no standing pointer (finding 4).
- D4, other texts point and never restate: C6, C7 and C8, **incomplete** (findings 1 and 3).
- D5, the refusal, the stored reason, no run agent gives one, and the agent reports to the orch: C4, plus the spec's report rule.
- D6, own file under `contracts/`, no skill as source: C1 and C6, with one leftover in finding 3.
- D7, a board verb prints it: C2.
- D8, the named texts shrink or point: C6, C7 and C8.

**Findings**

1. **BLOCKING, design.** `internal/dobbyengine/triageagent.go:72-81`
   - Summary: the triage agent's Go-filled "Your writes" text still restates the recipe and profile rules, and contradicts the new set.
   - It says "A note whose work needs a Discussion before any code becomes a draft motif task of its own", with no type limit. The set allows that for a `feature` only, and for a `bug` or `enhancement` only with a reason this agent may not give.
   - It also fixes the profile by group size: "profile `light` for a group of one note or `solid` for a bundle". The set gives `solid` to a lone note that needs more review, and `research` or `driver` to a `research` note.
   - This is the prompt of the agent whose motif tasks caused the entry. The goal says the other texts "point at it, or render it in, and never restate it". The board refusal stops the bad write, but the instruction still asks for it.
   - Fix: keep only the write mechanics, and take recipe and profile from `lym board entry-types`.
   - Evidence: `internal/dobbyengine/triageagent.go:72-81`; `contracts/specs/board-entry-types-spec.md:8-16`.

2. **MEDIUM, decision.** `contracts/specs/beam-triage-spec.md:1`
   - Summary: the single triage instruction, its verb and the PATTERN rule for shared job texts trace to no goal point.
   - The goal asks for one entry-type set and for the triage texts to point at that set. It does not ask to merge the triage procedure itself (reading, release, `depends_on`, skip and override rules) into a second spec with a second verb.
   - The change description names it as an operator decision "given by message and is not written into the change's original statement of work". That makes it an unrecorded parent correction.
   - The same change covers `internal/beamcli/cli.go` (`triageRulesCmd`), the `PATTERN.md` line and the "Shared job texts" section.
   - Fix: leave the code in place and defer the finding to the run's parent for a ruling.
   - Evidence: `_lym/landing/summary.md:42-44`; `_lym/discussion/decision-record.md:10-38`.

3. **LOW, scope.** `plugins/ly/skills/board/SKILL.md:82`
   - Summary: short restatements of the set remain beside the new pointers.
   - The skill states the bug and enhancement motif rule itself, right after the pointer, though the goal says "the rule set never lives inside a skill body".
   - The `lym board profiles` help still says "docs for documentation, research for studies, driver for trials, walks and test drives against a real hub". That text predates the diff and was moved by it.
   - Fix: keep the field name `motif_reason` in the skill and drop the rule; point the help at `lym board entry-types`.
   - Evidence: `plugins/ly/skills/board/SKILL.md:81-82`; `internal/boardcli/picklists.go`, the `profiles` `Long` text.

4. **LOW, scope.** `internal/boardengine/motifreason.go:30-34`
   - Summary: the goal names run agents as readers of the set, but nothing points a darn, webster or loom agent at it.
   - Their skill lists hold neither `ly:board` nor `board-policy`, and no stencil of theirs names `lym board entry-types`.
   - The refusal they meet when they give a `motif_reason` does not name the verb either; only the missing-reason refusal does.
   - The effect is small, since these agents cannot make tasks.
   - Fix: name `lym board entry-types` in that refusal too.
   - Evidence: `internal/boardengine/motifreason.go:29-41`; `internal/agentconfig/template.yaml` role lists; the search in the tool call below.

**Tool calls**

- One Bash call with two searches. It read `orchPromotesResearch` in `internal/dobbyengine/triage.go`, to see whether `research` notes reach the triage agent: they do only where the `research-note` row does not read `orch`. It also searched the darn, webster, loom and parent stencils, the cli skill and `shipped.json` for board pointers. My context held neither.

I created no throwaway repository.
