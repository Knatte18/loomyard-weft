---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: The reflection stencil's Step 3 says a tent refusal is not retried and the issue goes as a board note through lym board upsert, Step 4 ends without a report only for another failure and records each note's slug, and the orch-role, role-findings and autonomy run-notice texts carry the same fallback. The reflection spec sets no ReadOnly, so the read-only lym row that refuses board upsert is not installed for it.
  - id: F2
    status: open
    answer: The arbiter ruled option (a), ruling arbiter-r1-63b137, but no commit of the range applies it. docs/tenter-network.md still says a tented program writes none of the hub's repositories, and the doc comments still carry the blanket clause.
  - id: F3
    status: resolved
    answer: docs/overview.md is no longer in the range's diff.
  - id: F4
    status: resolved
    answer: The summary's title and opening paragraph name the four refused writers.
  - id: F5
    status: resolved
    answer: intakeClose runs checkListed before the tented refusal, and checkListed reads only the local intake record.
  - id: F6
    status: resolved
    answer: landUnderLock calls tentedHalt as soon as pullRequestLanding returns with landing.merge set, before parentPushBlocks and the landing gate.
  - id: F7
    status: resolved
    answer: The board skill's Intake section states the tented close and import behaviour.
  - id: F8
    status: resolved
    answer: The blast radius reads github.
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: consistency
    location: docs/tenter-network.md:121
    summary: The arbiter's ruling on round-1 F2 (option a) is not applied. The page still claims a tented program writes none of the hub's repositories, and its What tenting disables list names only the four refusals. The blanket no-GitHub-write clause stays in landingshed deps.go and handback.go, boardcli doc.go, intake.go and intakestart.go, selfreportcli cli.go and the board skill.
    fix: "Apply ruling arbiter-r1-63b137. In docs/tenter-network.md: line 121, replace 'reads the hub's own GitHub repositories under the operator's token, and writes none;' with 'reads the hub's own GitHub repositories under the operator's token, and writes to none of them through a route;'. Line 124, replace 'so the routes allow no GitHub write.' with 'so no route allows a GitHub write.'. Under '## What tenting disables' (line 140), after the four bullets, add a paragraph saying that only these four refuse inside a tent: PR-Review's task push and pull-request writes, lym beam pr, lym beam ready, lym beam pr close and pair teardown's pull-request close are not refused inside a tent; the github route refuses their push, and their REST calls do not go through the github-api route. Drop the blanket clause from the comments that carry it: internal/landingshed/deps.go:98 (end the sentence at 'runs inside a tent.'), internal/landingshed/handback.go:87 (drop 'A tent makes no GitHub write, and '; keep 'a re-run in the same tent halts again, so the operator lands from a host shell.' as the sentence, capitalised), internal/boardcli/doc.go:102, internal/boardcli/intake.go:129 and :159 (drop ', which makes no GitHub write,'), internal/boardcli/intakestart.go:59 (end at 'a caller inside a tent.'), internal/selfreportcli/cli.go:11 (end at 'files nothing and refuses.'). The same clause sits outside the ruling's list, so drop it there too: plugins/ly/skills/board/SKILL.md:267 (drop ', which makes no GitHub write,'), the selfreportcli tentedRefusal constant at cli.go:45 (replace ', since a tented process makes no GitHub write;' with ';') and boardcli tentedCloseRefusal at intake.go:239 (replace ', which no process inside a tent makes;' with ', which lym refuses inside a tent;'). That last edit keeps the 'the board is written, but closing an issue of the hub's repository is a GitHub write' prefix that TestIntakeImport_UnclosedIssueReportsShortResultAndClosePayload asserts, and the selfreport row still matches 'file the report as a board note'."
---

### [MEDIUM] The ruling on F2 is not applied: the page and comments still say a tent makes no GitHub write

**Location:** `docs/tenter-network.md:121`

**Issue:** The decision record's `## Rulings` holds `arbiter-r1-63b137`, which settles round-1 F2 as option (a): narrow the claims, and build no new guard.
The round-1 fixer report says no ruling reached that round, and no commit of the range touches the named sites since.
At HEAD, `docs/tenter-network.md:121` says a tented program reads the hub's repositories "and writes none".
Line 124 says "the routes allow no GitHub write", and the `## What tenting disables` list at line 140 names only the four refusals, with no word on PR-Review, the beam pr verbs or pair teardown.
The comments the ruling names still carry the clause: `internal/landingshed/deps.go:98`, `internal/landingshed/handback.go:87`, `internal/boardcli/doc.go:102`, `internal/boardcli/intake.go:129` and `:159`, and `internal/boardcli/intakestart.go:59`.
The same clause sits in `internal/selfreportcli/cli.go:11` and `:45`, in `internal/boardcli/intake.go:239`, and in `plugins/ly/skills/board/SKILL.md:267`, which the F7 fix added.
The prior-findings section marks F2 as ruled in scope, so this round carries it as fixer work, class `consistency`.

## Rejected

- No new BLOCKING finding on the changed hunks.
  F6's move puts `tentedHalt` after `pullRequestLanding` and before `parentPushBlocks`, `actOnOutcome` and the gate (`internal/landingshed/finalize.go:578-591`).
  The reopen halt in `landingForDecision` still runs before `api.Reopen`, and `dropRecordedPullRequest` halts before `closeIfOpen`.
- The board-note fallback in the orch, autonomy and friction texts names `lym board upsert`.
  Only a `ReadOnly` launch spec installs the read-only lym row that refuses it, and only `internal/autonomyengine/answerer.go` sets one.
  So no refusal or stencil here names a step the session's settings deny.
- `TestCommand_RefusedBeforeTransport`'s tented row uses `t.Setenv`, and the test and its subtests do not call `t.Parallel`, so the row is sound.
