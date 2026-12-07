---
round: 1
focus:
  - "internal/dobbyengine/nudge.go nudgeTakesIdle against chaseStall, nudgeFirst and the idle stall's own opening conditions: in which states is the quiet notice suppressed while no nudge or piecer follows? Check a row visit whose one nudge is already spent, differing quiet and idle thresholds or agent reads, and a stall that never opens."
  - "internal/dobbyengine/runnotice.go, the quiet-notice early return: what does keeping the episode key and returning early do to the memory, to later notices of the episode, and to a run whose level or declared wait changes afterwards?"
  - "internal/autonomyengine/wait.go and shuttleengine.HeldNoticeAgent: does the strand name read from a real held-turn notice, as it arrives in the module's mailbox, equal the asker name the wait is keyed by? Do other notices that need the orch pass as before?"
  - "Wait lifecycle in internal/autonomyengine: which events should end or restart a wait? Check answers that do not pass through the module's relay, an agent's posts or questions that do not pass through forwardPost, a finished or restarted agent under the same strand name, and an answer that did not tell the agent to wait, each against the board entry's second Work bullet."
  - "internal/autonomyengine batching and release: is anything of the original post lost between batching and mailBatched, such as tags, halt stamp, hold handling or marking in creel? Check the failure paths of releaseWaits and a notice arriving at or after the bound, including whether the bound alone sends what the entry says it should."
  - "internal/autonomyengine/release.go offer: does the second board read cover every way an offer goes stale, including a project offer with some members released, and what happens to the offer line and fingerprint built from the first read?"
---

Seeded from the board entry and a read of the diff; no round has been judged.
