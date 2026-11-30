```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings (fix-consistency lens).

**LOW**: `docs/research/speed/gate-test-parallel-2026-11-30.md`, `## Method`, table row `tier2 with` (`<the 10 packages with tier2 tests>`) and the sentence after the table, "tier2 has 10 packages with tests, and the tier2 command ran all of them."
The rewrite may misstate the arguments the measured call was given.
- The text it replaced said the call named 13 packages (`<the 13 packages whose tests call tiergate.Require(t, 2)>`) and that "the tier's command ran 10", with three "left out of its test targets". That reads as 13 arguments passed and 3 dropped by the gate.
- The run record's `command` field lists the 10 targets of the underlying `go test`. It does not show which arguments `lym gate test` received.
- If 13 were passed, the Method table now shows a command that was not the one run. This follows the review's F5 `fix` text; I did not establish which arguments were passed.

I found no other disagreement:
- The report's brief, load table, `## Reading` and `## Change` agree with each other.
- The summary agrees with the report and with the live config as printed (tier1 set, tier2 not set).
- The new index line matches what the report measured.
- The searches for twins of the old wording turned up nothing else that needed the change.

Further tool calls:
- One `git grep` for `parallel=12`, `gate-test-parallel`, `13 tier2`, `only tier1` and `two runs that had` across the repository and `docs`: my context had no search for other places repeating the changed statements. Its one other hit, `docs/research/speed/fabric-test-speed-survey-2026-11-03.md:391`, is an older study's own statement and unaffected.
