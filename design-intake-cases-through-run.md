# Move dobbyengine intake cases onto dobbyengine.Run

`intake-cases-through-run` · Note · enhancement, dobby

## Seen (2026-12-03, intake-github-real-reads)

dobbyengine's `intakeHarness` keeps its List, Level, Notes, EntriesCreated and Post closures.
Their rows in `docs/research/no-fake-other-modules/mail-board.md` say the cases move to beamcli through the exported `dobbyengine.Run`.
`Run` needs the whole loop's Deps: a case whose tick starts an agent needs a recorded LLM session, and one that reads a posted line needs a live orch.

## Idea

Drive dobbyengine's intake cases through `dobbyengine.Run` over beamcli's `hubIntakeDeps` on a hubforge hub at tier1, once a recorded LLM session and a live-orch seam exist, and delete the matching `intakeHarness` closures.
