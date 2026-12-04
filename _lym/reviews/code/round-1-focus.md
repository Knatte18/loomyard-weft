---
round: 1
focus:
  - "Check every figure and quoted line in docs/research/farm-csharp-offline-proof.md against the two run records it names under the lym-csharp hub's _bolt/.lym/gate/runs and their logs: host, counts, wall and transfer times, per-project restore times, the NU1900 and VSTEST_ARTIFACTS_DIRECTORY lines, the absence of NU1301, sent_dependencies and the received package count. Do the records show that each command reached the path the report credits, and that the local record is a fair reference (same hub commit, same filter, tests run and not carried)?"
  - "Does each inference in the report follow from its evidence: that NU1900 shows the farm had no feed to fall back on, that the 17.12.0 package was sent because of the change in 83c515604 and was needed for the restore, that no restore was served from a cache already on the farm, that the local run skipped restore and build as up to date, and that no package the hub leaves out exists?"
  - "Check the report's setup claims against their sources: 68436b76c carries 83c515604, the lym binary used was built from it, the hub's commit, project layout, absent lock files, tier2 command and invocation, and the NUnit3TestAdapter to VSTestBridge to ObjectModel dependency chain with its versions."
  - "Do the report and the change description match the amended board entry, including both Added after Discussion entries on which calls to make and which run stands as reference, and does the change description claim anything the diff or the records do not bear out?"
  - "Check the report and its entry in docs/research/README.md against the repository's own rules for research reports (PATTERN.md and the matching pattern/ files, the README's own conventions): preamble fields and their values, outcome wording and its agreement between report and index, placement of the index entry, and any name of the writing tooling that the repository does not hold as its own subject."
---

The range is one commit that adds a research report and its index entry, with no code change.
The review's weight therefore falls on whether the measured claims hold against their records and whether the documents follow the repository's rules.
