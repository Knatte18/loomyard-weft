# Pick which harness gaps and which language the survey ranks to act on

`harness-gap-survey-decisions` · Note · feature

The harness gap survey, `docs/research/harness-gap-survey.md`, ranks what lym lacks against OpenHands, Aider, Codex cloud, Claude Code's multi-agent features and Vibe Kanban.
Each ranked gap becomes a note only once the operator picks it.

Findings that ask for a decision:

1. A spend cap per run and per hub, with the running cost shown while a run works (about 500 to 800 lines).
2. One view of every hub on a machine: running runs, halts and waits for the operator (about 600 to 1,000 lines).
3. A loop detector inside a session, after a count of loops in past transcripts (about 300 to 500 lines).
4. Language-server diagnostics in agent sessions: declined.
   The operator tried language-server use with quarry and found only cost, no gain (2026-12-13),
   and ruled out an LSP server on 2026-10-18 as one more daemon with one language per server
   (`docs/research/quarry/tsa-quarry-2026-10-24/report.md`).
5. A setup check verb for a new machine's prerequisites (about 300 to 500 lines).
6. Recurring tasks the dobby files once each period (about 400 to 600 lines).
7. Reviewer comments on lym's own PRs fed back into a fix round (about 600 to 900 lines).
8. Which language to add first: the report picks Rust, then C or C++, then Java or Kotlin; a Rust row that runs on this machine is about 200 lines, TypeScript-row parity about 1,500 to 2,000.

The report's "Gaps not worth closing" section lists the gaps it advises leaving, each with its reason, for the operator to confirm or overrule.
The operator reviews the rest later (2026-12-13).
