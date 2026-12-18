---
round: 1
focus:
  - "Flood count against the record's idea of a threshold of untrusted open issues: `intakeStart` in internal/boardcli/intakestart.go counts waiting issues after left-out ones are removed, and the autonomy timer leaves out every already-named one. Settle whether a flood that arrives a few issues per interval, or grows after some were named, is capped as intended."
  - "Flood memory in `runIntake` (internal/autonomyengine/intake.go): trace `Intake.Flood` against the earlier `memory` snapshot, a failed mail, a failed or refused listing, the bool returned while a flood repeats, and a flood that drops below the threshold and returns. Settle whether 'named once until a listing finds none' holds on each path."
  - "Unbounded lists that remain: the record names the agent's start prompt, API calls and slowness. Check every output, mailed line, prompt and cache that still carries per-issue numbers or per-issue requests under a flood (`left_out`, the dobby conclude path and intake record, `lym board intake start` output) against the change's claims in docs/overview.md and the commit message."
  - "Issues past the first five: find who reads `waiting`, `waiting_summary` and the module's `Intake.Waiting`, and settle whether issues the orch never saw by number can still be vetted, or are remembered as named and never surfaced again."
  - "`ReadOpenIssues` in internal/hubissues/hubissues.go no longer fetches comments for an untrusted author's issue: check every caller for a use of those comments or of anything derived from them beyond the trust verdict."
  - "Coverage of the changed behaviour: the module's flood path in handover_test.go, the dobby `waitingClause` summary, the `WaitingSummary` boundary at five, and the threshold boundary. Settle whether each test checks what it says."
  - "Wording of the flood text in role-intake.md, autonomy-kind-intake.md, `floodLine`, the command help and the package docs: settle whether they agree with each other and with the code on what a flood stops and when intake resumes."
---

Seed pass: no round has been judged yet.
The decision record holds only its Goal section, with a "Seen" and an "Idea"; the other sections are empty, so the Idea is the scope measure.
The run has no plan directory.
