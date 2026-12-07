```yaml
lens: fix-consistency
outcome: reported
```

Task: check, through the fix-consistency lens, that the round-1 changes agree with the sibling decisions, criteria and cross-references they touch.

I checked the changed text against its siblings: D1 and D2 (the install in `gate.build`), D10 (`node_modules`, the shared-build field), D13 and D14 (`Version` with the digest, held files, the kept tree), D11 and D10 (`--passWithNoTests` and step 3), D8 and D10 (the test-side rule), D9's criterion (dropping `.jsx` onto `.tsx`), the D3, D10, D13, D14 and D17 criteria, the Constraints and the support log. All agree except the two items below.

1. **LOW** — Auto-mode assumptions, "The farm installs with scripts off (D14)". This line was not updated to match the changed D14. D14 no longer guarantees scripts off. Its new bound says: "The `gate.build` command is the hub's to write, so a build without `--ignore-scripts` runs install scripts on the farm." The assumption should read as conditional on the documented build, for example "The documented build installs with scripts off (D2, D14)".

2. **LOW** — D6, "A server dependency kind's existing `settings` method points a run at its directory, as nuget-lock's does today". The changed D14 now says npm-lock's "`settings` returns none, since `settings` gets the cache root alone". npm-lock points the run at its cache through the new run-preparation method instead. D6 states the `settings` rule for every dependency kind and does not mention that exception or the new seam. A reader of D6 alone would expect npm-lock's `settings` to set `npm_config_cache`.

Throwaway repositories created: none.
Tool calls beyond context: one grep of `decision-record.md` for install, `node_modules`, `settings`, test-side and `--passWithNoTests`. I needed the line positions of the unchanged sibling text after the edits, which my context showed only as edit fragments.
