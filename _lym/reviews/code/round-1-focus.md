---
round: 1
focus:
  - "internal/reedcli/barpush.go and internal/reedengine/barstate.go: the push remembers what the server holds, by session name. Does a tmux server restart, or a session killed and recreated under the same name between two wakes or between two discovery cycles, leave options unset while the cache says they are set?"
  - "runBarPush and runWatchdogLoop: how long until a newly entered session, or a click, shows on the bar? Cover a session entering while the wait is backed off, a signal arriving during a run, a failed push, and a hub scratch directory or signal watch that is not there."
  - "slackcli.BarLine, fabriccli.SyncStatusLine and autonomyStateLine now run inside the long-lived watchdog. Does anything they read depend on the caller's cwd, environment or role, or get cached for the process's life? Can one slow or blocking read stall the push or its shutdown, and what does repeated computing per session cost or log?"
  - "internal/reedengine/bar.go: do the formats that read a user option draw the same as the former `#()` job output did, including any style sequences or `#` characters in the sync text and the expansion of an option inside status-format?"
  - "Which processes can leave the bar without a pusher or with a stale one: no watchdog running for the hub, an older watchdog still alive, `watchdog: off`, a session enterSession cannot resolve, or an older server still pinning `#()` jobs that call the removed verbs? Check the change description's Merge danger section against the answer."
  - "enterSession reads the button place once. Is the orch directory right for the prime, a beam and a task session, including after a failed read or a place that changes, compared with how @lym_orch_dir was set before? Is anything left setting or reading @lym_orch_dir or the removed verbs?"
  - "The answer key asks to measure first, to read run state from the dobby's and creel's records, and to report load before and after with the same number of runs. Which of these, and which processes it names, does the diff and the change description leave out?"
---

Seed focus for round 1.
The diff replaces polled status jobs with a cached push from a long-lived daemon, so the main risks are cache invalidation, latency and behavior that depended on running in a fresh process.
