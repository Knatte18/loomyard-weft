# A run whose account switch answers no waits out the usage limit, and every caller that bounds a run extends its deadline by the wait

`usage-limit-wait` · Task · feature, shuttle, claude, shed, arbiter, dobby, gate, loom, batten · draft

Decision record: [Sketch](decision-usage-limit-wait.md)

Depends on: [`account-rows-at-launch`](design-account-rows-at-launch.md), [`dobby-tick-judges-all-runs`](design-dobby-tick-judges-all-runs.md)

Filed from the Sketch `board-entry-claude-account`.

Takes: account-rows-at-launch's SwitchAccount, which answers false for a fixed row; the run loop's injectable clock (run.clock, wait.go) and UsageLimit.ResetsAt from the engine's ActivityReader (internal/shuttleengine/activity.go); usageLimitFallback (claudeengine/accountswitch.go), which the wait may take through the engine seam or move into shuttleengine; the tackler's extendDeadlineByPausedTime and its PausedWithin wiring (loomcli/drivewiring.go, battencli/drive.go); dobby-tick-judges-all-runs' rework of the dobby tick that settles describe and tidy.
Delivers: D9's run wait and its callers: at both sites that take a false switch, switchAccountAtLimit (which hands the limit to retryAPIError) and switchAtLoadLimit (which leaves it to the load hold), the turn end is held without counting or re-sending until the limit's stated reset or usageLimitFallback after it, never later than seven days after the limit was read, and then re-sent once; another limit starts another wait; the run's deadline does not end it, a stop or pause does; the run records each wait where its caller reads it, as the pause record does; sheddriver's tackler (beside extendDeadlineByPausedTime, the marker check on re-entry included), shedarbiter's call, dobbyengine's describe and tidy strands and gatefixer's await extend their own deadlines by the recorded wait before every deadline check; the orch watcher keeps its own wait.
Exports: The recorded usage-limit wait of a run, read as a duration within an interval beside the pause record's paused time.

The part changes these packages:

- internal/shuttleengine (about 450 changed lines)
- internal/shuttleengine/claudeengine (about 20 changed lines)
- internal/sheddriver (about 150 changed lines)
- internal/shedarbiter (about 150 changed lines)
- internal/dobbyengine (about 220 changed lines)
- internal/gatefixer (about 120 changed lines)
- internal/loomcli (about 30 changed lines)
- internal/battencli (about 30 changed lines)
