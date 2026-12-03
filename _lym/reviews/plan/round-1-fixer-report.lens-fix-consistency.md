```yaml
lens: fix-consistency
outcome: reported
```

Task: check, through the fix-consistency lens, that this round's plan edits agree with the sibling cards, the overview decisions and the cross-references they touch.

**MEDIUM — `00-overview.md` "Decision: packages beyond the record's list" not updated for the packages the fix brought in**
- Changed text: card 22 now edits `internal/configengine#Dirs`, `#LoadOrTemplate` and `#readLayer`, and extends `internal/configengine/doc.go`. Card 23 now edits `internal/beamcli#waitReminderDeps` and `internal/orchengine#WithPresence`, and extends the doc.go of both packages.
- Problem: none of `configengine`, `beamcli` or `orchengine` is on the decision record's package list. The overview decision that names every package beyond that list still names only `lymdirs`, `lymcwd`, `creelengine` and `battencli`, and its "Applies to" omits card 23.
- Evidence: `_lym/discussion/decision-record.md:40-62` lists the packages, and none of the three is there. `00-overview.md` "### Decision: packages beyond the record's list" still names only the four.

**MEDIUM — `00-overview.md` "Decision: import direction and seams" contradicts card 23's new wiring**
- Changed text: card 23 now says `superviseCmd` in areacli wires the three funcs "from `slackengine` and `hubgeom.SlackGeometryOf`/`hubgeom.SlackMachine`". It also says `orchengine.WithPresence` and beamcli's `waitReminderDeps` ask `status`/`presence` "through the verb".
- Problem: the verb call needs `areaengine.DialInside`, the same route card 23 uses for the starter.
- Evidence:
  - The overview still says areacli imports only `areaengine`, `hubregistry`, `hubgeom`, `reedengine`, `lymtemp`, `proc` and `runproc`, which leaves out `slackengine`.
  - The direct-import list (`hubgeom`, `slackengine`, `creelengine` and the two engines) leaves out `orchengine`. Read in context, "the two engines" means the claude and codex engines of cards 19 and 20.
  - The decision's "Applies to" (cards 9, 12, 14 to 24) does cover card 23, but its text is now stale.

**LOW — `01-lymtemp-area-root.md` ImpactSummary is stale after F2**
- The card now creates three exported functions (`AreaRootPath`, `OpenAreaRoot`, `Root.NewRun`).
- The ImpactSummary still reads "Adds two exported lymtemp functions".

**LOW — `17-host-refusal.md` ImpactSummary is stale after F5 and F8**
- The summary still reads "three flag-taking verbs, reed window and two machine walks gain the same check".
- It omits the claudeengine `recordedHubAccountDirs` walk that card 17 now edits.
- It omits that the area-root cwd refusal is now bounded to processes outside every area.

**LOW — `23-area-slack-relay.md` ImpactSummary is stale after F3**
- The summary still reads "The relay's start, stop, presence and status gain an inside-area route".
- The card now also routes creel's `RelayPostReady`, `lym slack start`/`back`, the turn-end hooks, the bar and toggle, dobby's reminders and `orchengine.WithPresence` through the verb.

Outside my lens: card 22 now says `beamSlugs` and `receiverPaused` open their reads through `OpenBeneath`. Those reads go through `hubgeom.DobbyStart(prime).Beams()` and `lymcwd.NamedWorktree`/`orchPaused` (`internal/slackcli/wiring.go:227-238`, `:416-428`), whose packages are not under card 22's Edit. That is for the fix-claims and fix-affected-set lenses to judge.

I created no throwaway repositories.

Tool calls:
1. `ls _lym` and a grep for the package list: to find the decision record's package list, which my context did not hold.
2. `sed` of `decision-record.md:38-48`: the first half of that list.
3. `sed` of `decision-record.md:48-75`: the rest of the list, to check which packages the overview decision must name.
