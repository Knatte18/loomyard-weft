```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the round-1 fix change set.

Findings whose set I left unchecked: none (I reran the searches for F1, F3, F8 and F9; F5's two runners are covered in context).

1. `LOW`. F8's set: `internal/loomshed/verifygate.go:96-97` still lists the unjudged results as only a runner crash or a memory pressure stop.
   The same gate is terminal on `res.Unjudged()` (`:236`, `:277`, `:348`), which includes `PrebuiltLost`.

2. `LOW`. F8's set: `internal/landingshed/doc.go:155` still says "a runner crash, a memory pressure stop or a gate config refusal judged no code".
   Line 157 mentions the lost binary only as "So does a gate run…" for halting. This is readable but is the one list of the four sites in `landingshed` left in the old shape. Drop it if the next sentence is judged enough.

3. `LOW`. F1 changed `stopsCall`; `internal/gatecli/doc.go:44-45`, the `--stop-on-fail` paragraph, still names only the crash and memory-pressure runs as stopping nothing.
   The lost-binary exception was added only at about `doc.go:159`, in the prebuild paragraph. `internal/gatecli/cli.go:217` ("bar a crashed test runner") was already incomplete before this fix.

4. `LOW`. F1 split the line in two; `internal/gateslot/doc.go:208-213` ("Watchdog and timeout lines") describes only the per-run print ("when a failed tier run's prebuilt lym binary vanished") and says "Each such line has one renderer … one finder".
   It does not mention the call's closing `PrebuiltLostLine`, which is the line readers act on; the per-run notice is now a separate renderer and finder.

5. `LOW`. F3: the doc on `trim()` and `chooseTrim` in `internal/farmserve/trim.go` says a trim removes items "until they hold three quarters of their bound or less" (`farmserve/doc.go:123` says the same).
   `chooseTrim` subtracts a held prebuilt binary's bytes as if it were removed (`held -= item.bytes`; `inUse` is its only skip). `removeItem` then returns `errItemHeld`, no replacement item is chosen, and the caches can stay above the target.

Not a finding, noted: `judgeDotnetRedFirst` (`internal/gatecli/redfirstdotnet.go:359-362`) reads the crash and pressure lines but not `FindPrebuiltLost`. It matters only for a .NET hub that prebuilds `cmd/lym`, which I judge not realistic.

Tool calls (no throwaway repository created):
- grep for lists of unjudged kinds across `.go`/`.md`: F8's set beyond the sites the review named was not in context.
- grep for readers of the closing lines and cleaners of the prebuilt store: callers outside the changed files were not in context.
- sed of candidate passages (`loomshed`, `redfirstdotnet`, `landingshed/doc.go`, `gateslot/doc.go`, `gatecli/doc.go:40-48`) plus a config-refusal grep: those spans were not in context.
- grep for `--stop-on-fail` and hold references in help text and `pattern/`: not in context.
