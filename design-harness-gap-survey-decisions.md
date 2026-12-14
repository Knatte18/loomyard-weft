# Pick which harness gaps and which language the survey ranks to act on

`harness-gap-survey-decisions` · Note · feature

The harness gap survey, `docs/research/harness-gap-survey.md`, ranks what lym lacks against OpenHands, Aider, Codex cloud, Claude Code's multi-agent features and Vibe Kanban.
Each ranked gap becomes a note only once the operator picks it.

## Settled

- Language-server diagnostics in agent sessions: declined.
  The operator tried language-server use with quarry and found only cost, no gain (2026-12-13),
  and ruled out an LSP server on 2026-10-18 as one more daemon with one language per server
  (`docs/research/quarry/tsa-quarry-2026-10-24/report.md`).
- Language: Rust first, picked by the operator (2026-12-14); a task builds the row, and the quarry hub its grammars.
- Reviewer comments on a PR: the PR-Review row already works a pull request's comments with the operator.
  The open gap is only fetching them without the operator in the pane.

## Still open

1. A spend cap per run and per hub, with the running cost shown while a run works (about 500 to 800 lines).
   Every run is on subscriptions, so a cap would guard quota rather than money.
2. One view of every hub on a machine: running runs, halts and waits for the operator (about 600 to 1,000 lines).
   The hub view the sampler task sketches may cover it.
3. A loop detector inside a session (about 300 to 500 lines).
   How often lym's sessions loop is unmeasured; a count from past transcripts comes first.
4. A setup check verb for a new machine's prerequisites (about 300 to 500 lines),
   or a helper that installs them; the operator has seen little use in a check alone.
5. Recurring tasks the dobby files once each period, such as periodic upkeep (about 400 to 600 lines).

The report's "Gaps not worth closing" section lists the gaps it advises leaving, each with its reason, for the operator to confirm or overrule.
