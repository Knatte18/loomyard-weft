```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F1 and F3; F2 was fixed differently, so it is outside this lens).

no findings

Cases I tried against F1, from the code already in context, none of which breaks anything:
- The release gate keeps the two-minute update bound.
- A failed deploy install re-marks the farm with `Updating` false, so it does not get the 30 minutes.
- Farm-first calls with a local candidate still stop at `FarmFirstWait`.
- An update that also leaves the build lacking reads as `updating` with `awaitsRelease` false, so the two bounds do not combine on one refusal.

F3's comment matches the grace switch.

Tool calls: none.
