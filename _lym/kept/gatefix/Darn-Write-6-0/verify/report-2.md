These failures are the guard pass's, which the row's own gate call does not run. Re-run them with `lym gate test --gate darn-guards` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.

The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/area-trial-lyt/.lym/verify/verify-2.log

Log tail:

{"error":"gate test: the //lym:only marker of TestAgentFiledIssues_NoCreateIssueOutsideSelfreport in cmd/lym names the gate key \"parent-align\", which gate.gates does not hold; way forward: name a key gate.gates holds in the marker, then re-run the same command","ok":false}
