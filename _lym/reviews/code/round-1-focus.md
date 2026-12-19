---
round: 1
focus:
  - "internal/dobbyengine/tenterpolicy.go watchTenterPolicy: trace each failure of the new LagLine read and of the lag post (an unreadable or unparsable grants file included). Which other notices and watches still run, what gets recorded, and does the order of the two posts and the state write repeat or lose a line?"
  - "Lag memory: does comparing the whole lag line match 'once for each set of keys' across a dobby restart, a tenting switch, a failed read and a lag made good and then back? Does the line name the file and the keys as the decision record asks, with a way forward the orch can act on when a hub differs on purpose?"
  - "internal/tenting/policylag.go AgentPolicyLag: check the key comparison against the shapes the real grants file holds (lists, nulls, empty or non-mapping documents, a key held by one side only, dotted or non-string mapping keys) and whether an approved file or any file it pulls in can lag in a way it misses."
  - "internal/tenting/tenterlines.go and cmd/lym/main.go runTenter: check against the pinned tenter module's source how the skipped-path line is written (which writer, one Write per line or not, exact wording) and whether wrapping the writer changes anything else tenter does with stderr, including the confined program's. Does the test or any other check tie the pattern to tenter's real output and prove the wiring?"
  - "Dropping the line for every missing: skip entry: compare with the decision record's 'the narrower way the code allows', and list which entries of the shipped agent policy and of a hub's policy this silences, any whose absence the operator should still hear of included."
  - "internal/dobbyengine/doc.go: lines about the budget alerts were removed to hold the file cap. Is any of that contract now stated nowhere, and does the remaining text still match the code?"
  - "Claims in docs/research, docs/overview.md, pattern/PATTERN-sole-parsers.md, the commit messages and _lym/landing/summary.md (for example that no tented start prints the line, and that the child's stderr is untouched): check each against the code, and check that other places describing the tenter policy watch or the lines a tented start prints still agree."
---

The decision record is the only answer key listed, and there is no plan.
The entries follow its two decided changes (name the policy lag to the orch without editing the approved file; stop the repeated absent-`.claude` notice) and its ask for proof in existing tests.
None of them states a verdict.
