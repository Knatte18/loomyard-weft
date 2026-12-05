---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: handler
    location: contracts/orchrole/role-autonomy.md:312
    summary: Reaching Slack says every line other than the four action lines never opens with [operator], which contradicts role-slack.md's rule that a reply meant for the operator opens with [operator] and would stop an answer to the operator's own Slack message from reaching Slack under halts or full
    fix: "In contracts/orchrole/role-autonomy.md, Reaching Slack, replace the line `Report every other line in your pane only, a released line and any other status line included:` with `Report every status line in your pane only, a released line included:`, keeping the next line (`it never opens with [operator] and never goes to <shortname>:SLACK.`) as it is. This narrows the pane-only rule to status lines, as the decision asks, and leaves role-slack.md's rule for replies meant for the operator standing."
---

### [MEDIUM] Reaching Slack's pane-only rule covers every line, not only status lines

**Location:** `contracts/orchrole/role-autonomy.md:312`

**Issue:** The decision takes the released line "and any other status line" out of Slack.
Reaching Slack instead says "Report every other line in your pane only, a released line and any other status line included: it never opens with `[operator]`", where "every other line" is every line but the four action lines.
`role-slack.md:21` still says "While the presence is slack, open every reply meant for the operator with `[operator]`, whatever your autonomy",
and under `halts` or `full` the turn-end hook posts only a reply that opens with `[operator]` (`role-slack.md:20`, `docs/overview.md:1059`).
An orch answering the operator's own Slack message under `halts` or `full` now meets two rules that disagree; if it follows Reaching Slack, the answer never reaches Slack.
The change description's design decision says such an answer still opens with `[operator]`, which the role-autonomy text as written does not bear out.

## Rejected

- The joined `slackKindPhrases` literal runs past 120 characters on one line: `gofmt -l` is clean, the package already holds longer code lines, and no repository rule caps Go code line length.
- A stray `[operator] released <slug>:` post from an older build now records its hub event with an empty slug: the post and its text are still stored, and the decision sends no released line to Slack, so this is the intended behaviour.
- Heddle `orch-rules` is left unchanged: it is hub records outside this repository, and the decision schedules its removal for after landing.
- Merge danger `two-way` with blast radius `orch`: the diff changes no record or board format, no config meaning, deletes no data and pushes nothing outward.
