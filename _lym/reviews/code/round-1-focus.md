---
round: 1
focus:
  - "Scope against the answer key: the decision record's Goal states the gap, says closing it needs a record a running tool call keeps fresh, and also quotes the earlier arbiter ruling that accepted the gap with one doc sentence. Settle which of these this task asks for, and whether the diff delivers it for each provider the Goal names (claude and codex)."
  - "Meaning of a live driver: the session beat is touched on a timer while the session is open, working or not. Trace every consumer of battenshed.DriverLive and DriverRecords (dobby child-driving and halt-quiet readings, revive spend and unspend, any other) and settle what each now does for a driver session that stays open but idle, stuck at a prompt, or finished, and whether any recovery or pass that relied on the records going stale is lost."
  - "The beat's premise: check that Claude Code runs the status line on its refresh timer while one tool call runs, in every way an llm driver session is launched (tented, resumed, relaunched), that the interval stays inside shedverbs.DriverBeatStale, and that no launch path leaves a driver without this status line. Say what evidence in the tree supports it and what test covers it."
  - "Status line command: check the touch prefix for quoting, exit status and output when the touch fails or the run directory is gone, its effect on the cached-line and lym fallback paths, and whether tests cover those cases."
  - "A new file in the run directory: check whether anything that enumerates, cleans, copies, syncs or reads activity from run-directory files must know about SessionBeatFileName, including ReadAgentActivity and other last-activity readings the new constant's doc says exclude it."
  - "Stale or inaccurate wording: search doc comments, help text, patterns and docs outside the diff for claims that only hooks write the driver records, that they show a working session, or that a long tool call lets them go stale; check the changed comments against the code, codex included, and the change description against what the diff does."
---

Seed for round 1. The diff is one commit that adds a session beat touched by the Claude status line and counts it in the driver's liveness reading.
The entries name open questions only; none has been judged.
