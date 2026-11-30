---
round: 1
focus:
  - "Measurements against their sources: do the figures, ranges, pass/skip counts, overlap table and per-package comparisons in docs/research/speed/gate-test-parallel-2026-11-30.md agree with each other, with the gate's run records, with docs/research/gate-cpu-study.md, and with _lym/landing/summary.md and the commit message? Include the 'No run beside a measured run failed from it' claim and what evidence backs it."
  - "Improvement claims: the tier1 gain is stated against the study's runs without the flag (report, summary, commit message), and this branch ran no tier1 run without it. Do the before figures come from the current code, and is every set-up difference between the two sets (commit, GOMAXPROCS, slots, load beside the run, command flags) named where the claim is made?"
  - "Decision compliance on the calls: compare what ran with the allowed set (number of calls, including the repeat without --no-carry that the report mentions; tier2 'over every package with tier2 tests' where the report says only 10 of 13 ran; slot wait, wall, per-package time and failures recorded for each call). Are the stated package count and the reason for the left-out packages true of the tree?"
  - "Config application: does the hub's gate config (lym config gate --print) carry what the report and summary say for tier1 and tier2, with the existing flags kept? Is withholding the flag from tier2 on the ground of an unmoved wall licensed by the parent's rule, which ties 'applies nothing to that tier' to a failure the flag causes?"
  - "Merge danger and description: does the 'two-way' / 'docs' call cover what the change can break, given the description names a live hub gate config edit outside the diff that affects other gate runs?"
  - "Report as a repository document: does it follow the repository's rules for research docs (location, any index or README it must be listed in, naming of tooling the repository does not itself hold), and are its causal statements (why fabricengine gains, why loomcli gains nothing, what the GOMAXPROCS default does) supported by the tree or the measurements?"
---

Seed focus for round 1.
The range is one commit that adds a measurement report; the config edit the decision record asks for lives outside the diff.
