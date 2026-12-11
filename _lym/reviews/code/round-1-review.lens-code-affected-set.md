```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set — what the diff's changes force outside the lines it touches. I used 6 tool calls (greps only), and the manifest covers the rest. I read no card file or contracts diffs, only the diffs in my inherited context. That means `contracts/orchrole`, `contracts/stencils/*` and `docs/overview.md` were checked only by grep.

## Per change: set found, covered or not

- **Drop of `slack-operator-only` and its reads:**
  - Covered: production, tests and docs hold no `slack-operator-only`, `ActionSlackOperatorOnly`, `orchAutonomous`, `OrchAutonomous`, `TurnEndPath`, `TurnEndsDirName`, `ReadTurnEnd`, `WriteTurnEnd` or `no-answer` outside `docs/research/` and a historical test-time table.
  - The `hookActionNoAnswer` constant, the hook help text, the relay refusal and the relay notice are gone.
  - `RelayNoticePrefix` stays, since other relay notices use it.
  - The `TurnReply` mark stays, as the plan fixed.
  - Not covered: the stale comment in finding F2.
  - Not covered: the stale `unread column` wording in finding F1.
- **`Decide(action, Reading)` signature:**
  - Covered: a grep for production `Decide(` calls not built from a `Reading` found only `pawlwiring.go:198`, which is itself a `Reading{...}` on a continued line.
  - Covered: `shedrecipe.Env.FullAutonomy` has no remaining reference.
  - Covered: the old `AutonomyWithRefusal` triple-return pattern has no remaining caller.
- **Bouncer hook split and `at_hard_cap`:**
  - Covered: the escalation header, state, facts reader, `ExtraRoundOpen` and `awaitsOperator` are consistent.
  - Covered: the test fixtures that build `EscalationFacts{AwaitsOperator: true}` were updated to add `AtHardCap`.
  - The escalation brief and decide-verb texts were reworded.
- **`beam.autonomy_cells` key:**
  - Covered: the key is declared and classified Guard in `ConfigSpec`.
  - Covered: `BoardSettingKeys`, `PATTERN-config-layers` and the template are updated.
  - Not checked, because I did not read the `landingshed` or `configreg` diffs: whether `configChangeNotice` skips the key and whether the `CheckResult` hook is registered.
- **Prose and glossary:**
  - Covered: a grep of `contracts/orchrole`, `contracts/stencils/autonomy`, `board-policy.md` and the glossaries finds no `set beam.autonomy` step and no rule naming levels.
  - Covered: the glossary carries the halts, full autonomy, knock-off and cell override lines. The full-autonomy line has the Slack clause dropped, per the added entry.
  - Covered: `docs/overview.md` mentions overrides, `AUTONOMY.md` and the enforcement column.
- **PATTERN:**
  - `PATTERN.md` carries the declared text for `PATTERN-autonomy-table`, word for word, and its background is updated.
  - Not covered: the stale wording in finding F1.

## Findings

```yaml
- id: F1
  severity: LOW
  class: consistency
  location: pattern/PATTERN-autonomy-table.md:30
  summary: Background still says an unread level "answers the row's unread column", but the diff made each row's unread field a verdict (actionRow.unread is a Verdict).
  fix: Reword the line to say a level a site could not read answers the row's unread verdict, which no override changes. This matches decision D9's wording.
  evidence: pattern diff context line "A level a site could not read answers the row's unread column"; internal/stopclass/actions.go actionRow.unread Verdict.
- id: F2
  severity: LOW
  class: consistency
  location: internal/slackcli/doc.go:22
  summary: The package doc keeps "the relay, not the hook, bounds the orch's own creel posts to &lt;shortname&gt;:SLACK". The diff removed the relay refusal (orchPostRefused) and the hook's bound, so nothing bounds those posts now.
  fix: Delete that sentence from the package doc. Keep "The pane shows every reply" only if it still adds something. Do not point at the relay.
  evidence: grep hit slackcli/doc.go:22; slackengine/outbound.go diff removes orchPostRefused and noticeRefusedPost.
```

## Tool calls

1. Grep for leftovers of the dropped row, the old hook and `FullAutonomy`: my context lacked a repo-wide search.
2. Grep for level-naming prose in the orchrole, stencil and glossary files, and for the Slack clause: I had not read those diffs.
3. Grep for glossary lines, `AUTONOMY.md` and `autonomy_cells` in docs and PATTERN, and the `AwaitsOperator` readers: I had not read those diffs.
4. Grep for production `Decide(` callers not moved to `Reading`, and old reader signatures: I had read only part of the callers.
5. Grep for `TurnReply` readers and hard-cap prose in stencils: my context lacked the readers.
6. Grep for stale Slack narrowing prose in docs, contracts, `slackcli`, `slackengine` and `heddleengine`: my context lacked it.

I created no throwaway repositories.
