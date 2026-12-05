# Decision for report-landed-extract-hangs: Accept the gap; the indexed slugs the board entry names now list and extract in under a second, and the tens of seconds left on older derived slugs is out of this task's fix.

`report-landed-ex-ruling-d9ca91` · Note · enhancement

The arbiter of run report-landed-extract-hangs ruled finding F1 of round 1 at Code-Bouncer on its own call, and closed the review segment on the ruling.

Ruling: Accept the gap; the indexed slugs the board entry names now list and extract in under a second, and the tens of seconds left on older derived slugs is out of this task's fix.

Follow-up, which the run does not wait on: New task — make `lym report landed --slug <derived slug>` and its --extract finish in seconds for older derived slugs (12.2 s for agent-builds-trimpath, 41.6 s for drift-child-error-in-halt), whose cost is parsing each board commit in the slug's span for the time join in readLandings (internal/reportengine/landings.go). Candidates are to skip the derived landing join on the --extract path, since ExtractLanded reads only LandedRun.TagCommit, or to bound the time join's board read while keeping the one-slug listing in agreement with the listing of every slug.
