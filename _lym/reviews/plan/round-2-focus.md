---
round: 2
focus:
  - "Card 8 (_lym/plan/08-loom-through-broker.md): read internal/loomcli/start.go startCmd's RunE and the tented `lym loom start` branch. Settle whether every call that reaches reed's tmux socket (reed.Up, ensureStatusStrand, FollowRun, spawnWatchdog over TmuxPath) is skipped or routed before the broker is reached, and whether the branch is gated on the LLM driver arm (mustUseLLMDriverArm) with the Go arm refused or handled, and the parked/working-driver cases settled."
  - "Card 8: read internal/loomcli/looparm.go stepStopRunner and its callers, and the tentedStep bullet. Settle whether a tented step stop reaches the broker rather than the in-process runner wire builds, and whether a tented `lym loom step` without --until-stop or with a run-id argument is refused or explained."
  - "Card 1 (_lym/plan/01-creel-broker-call.md): read internal/creelengine/client.go connLostError sites. Settle whether the retry fires only before any request byte is written, so a broker-start is never re-sent after the daemon may have served it."
  - "Card 7 (_lym/plan/07-webster-through-broker.md) and internal/webstercli/run.go: settle what a tented `lym webster run --fresh` does."
  - "Card 10 (_lym/plan/10-tented-reed-verb-refusals.md) against the overview's Shared Decisions and the decision record's D6 and Scope: settle whether each refused verb (reed list/status/remove, orch status/stop) reaches reed for work no broker request covers, and whether texts that point tented agents at those verbs stay true."
  - "Card 2 (_lym/plan/02-shuttle-brokered-runner.md) attachBrokered against the decision record's D6 join wording: settle whether a finished brokered run with a recorded result is reachable through attach or the plan records the chosen alternative."
  - "Cards 3, 9 and 11: settle file placement and line budget for internal/creelcli/cli.go (PATTERN-file-length), whether card 11's note of unrouted reed builder sites matches a repository search (internal/areacli/inside.go, internal/loomcli/wiring.go), and whether docs/overview.md's shuttle verb lists all gain join."
---

Focus entries restate the sites; the reviewer reads the code fresh.
