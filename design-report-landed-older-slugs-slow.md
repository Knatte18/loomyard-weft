# lym report landed --slug and --extract still take tens of seconds for older derived slugs

`report-landed-older-slugs-slow` · Task · enhancement, report · running · Code-Burler-Review

Follow-up the arbiter of `report-landed-extract-hangs` left open when it accepted that run's fix (`c5686f971`).

## Seen

`lym report landed --slug <derived slug>` and its `--extract` still take tens of seconds for older derived slugs:
12.2 s for `agent-builds-trimpath`, 41.6 s for `drift-child-error-in-halt` (the arbiter's timings, not measured again).
The cost is parsing each board commit in the slug's span for the time join in `readLandings` (`internal/reportengine/landings.go`).

## Work

Make both finish in seconds for those slugs. Candidates:

- skip the derived landing join on the `--extract` path, since `ExtractLanded` reads only `LandedRun.TagCommit`;
- bound the time join's board read while keeping the one-slug listing in agreement with the listing of every slug.

Read the `c5686f971` commit message first: a one-slug listing can already differ from the whole listing in two mis-join cases.
