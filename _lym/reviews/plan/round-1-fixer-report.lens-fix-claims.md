```yaml
lens: fix-claims
outcome: reported
```

Task: check that the claims in this round's plan edits hold against the code at HEAD.

**1. MEDIUM. Card 9 (`_lym/plan/09-listener-release.md`): the `Install` context sentence and the SIGTERM wait sentence**

`context.WithoutCancel` does not ensure that "an end never reads as a failed probe", and the wait does not cover a SIGTERM from `runproc.EndRole`.

- **Evidence:** `EndRole` also ends everything below the listener (`internal/runproc/end.go`: "The processes below them are ended too."). `planRecords` signals the record's process group and walks its descendants.
- **Effect:** the probe child of `RunProbe` (card 8) gets the same SIGTERM as the listener, whatever context it runs under. It dies, `Install` treats that as a probe failure, records the serial refused and returns a `*ProbeError`. A good release then stays refused until the pin changes or a higher serial arrives. This happens when `startFarmListener` or the replacing start ends a listener with no active run during a probe.
- **Change:** in card 8 step 1, a probe ended by SIGTERM or SIGKILL that its own bound did not send should return an ordinary error and record nothing. Other signals, such as a parse segfault, stay a failed probe. Then reword card 9's "so an end never reads as a failed probe" to rest on that rule.

**2. LOW. Card 9: the `ReleaseDown` seeding and verdict sentences**

The seeding rule puts the dev cause ahead of the refused cause, but card 8's `Decide` checks refused before dev.

- **Effect:** on a dev-stamped, linked machine that holds a refusal record, the connection starts with the dev cause. An offer of the refused serial then replaces it with the refused cause, whose way forward ("a newer signed deploy") does not fix a dev build. D6 says a dev-stamped listener's down reason names the dev build.
- **Change:** either order `Decide`'s dev check before its refused check in card 8, or order the seeding rule as `Decide` does.

The other added claims I checked against the transcript's code reads hold: the `newRelay` and `Down` writers, mux delivery order, the doc and PATTERN sentences being edited, and the `testmain` shape. I did not run card 11's container command or confirm the image's contents.

Tool calls: none.
