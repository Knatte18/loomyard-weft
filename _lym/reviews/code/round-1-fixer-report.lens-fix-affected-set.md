```yaml
lens: fix-affected-set
outcome: reported
```

Checked sites for F1, F2, F4/F5 and F6 against the whole repository.

**LOW — template.yaml:24 still says the seven-day forecast refuses no session.**
- The changed text is the sentence the fix qualified in `doc.go:140` and `claude-accounts.md:138`.
- The same claim sits in the `five_hour_target` comment in `internal/shuttleengine/claudeengine/template.yaml:24`: "the seven-day forecast refuses no session, but a seven-day window already at its limit does".
- That is a twin site of F4 and F5, and the fix left it unqualified. A launch with a known expected time is now also held to the seven-day limit to its end.
- The review named only the doc.go and md sites, so a gap of this kind is easy to miss.

**LOW — `accountroom.go:26-34` omits the known-time rule for an untaken reservation.**
- The comment on `LaunchRoomKeeper.ReserveLaunchRoom` says a known time "admits the launch only on an account whose usage windows have room". That fits the fix to F2.
- Its line 34 says a launch the engine never holds is admitted at once, which is the letter and prime case and not the untaken-reservation shortcut, so it is not contradicted. It does not describe the narrowed shortcut either.
- The doc sentence on a launch with a known time is now accurate, so I would not change this one.

**Covered:** every other site is aligned.
- `docs/overview.md:538` says dobby reserves room for the first launch and makes no claim that the first launch is unjudged.
- The only other `holdsPending` caller is the one at `launchroom.go:95`.
- The only `fitRefusal` caller is `fitOrder`, in `pickorder.go`. The F1 skip applies to every known-time admission through that one path.
- `UsageDirName` is used in `hubgeom/usagegeom.go` for the hub `.lym` path, in `shedrun/usage.go` for the worktree path, and in `lymdirs/doc.go`. F6 covers the lymdirs doc, and `dirs.go:190-193` was already updated in the diff.

**Calls made (3):**
- Greps for "refuses no session" and "seven-day forecast" across `.go`, `.md` and `.yaml`: the review named two sites only, and the set had to be rerun.
- Greps for the first-launch and untaken-reservation phrases: F2's premise is a set of sites.
- Greps for `UsageDirName`, `fitRefusal` and `ReserveLaunchRoom` callers, plus a read of `accountroom.go` and `pickorder.go` fitOrder: my context lacked those callers and the interface comment.

I created no throwaway repositories.
