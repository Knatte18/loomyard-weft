---
round: 1
focus:
  - "Comments-only check (internal/rewriteengine/comments.go, grammar.go): for each of Go, C#, Python, TypeScript and Rust, can an ordinary code change read as comments only, or an ordinary comment or docstring rewrite or addition read as code? Look at docstring detection, blank text between nodes, parse errors, and whether directivePattern counts the directive comments of each language as code without catching ordinary prose."
  - "Worker verdict (check.go, claudeengine/usage.go): do findWorker and checkTranscript judge the right transcript and the right messages in the flow the coordinator text describes, including a pilot run by the coordinator, a re-divided plan and a re-run block? Settle whether the skill names, file paths, model, effort and edit calls a real transcript records match what the check compares them with."
  - "Coordinator text against the commands as built (contracts/specs/rewrite-coordinator-spec.md, the two rewrite stencils, cli.go): do the `lym shuttle run` flags, the jq path, the plan file location, the spec path in the task body and each step (pilot, commit, `--exclude`, leads, merge-in, gate, no Code-Review) work as written and match the record's Goal and its later decision on failed blocks?"
  - "Divide (divide.go, cli.go): does it meet the record's rules on block sizing, one block per file per round, areas of neighbouring blocks, generated files, include/exclude and round selection, also when the worktree's anchor is not its root?"
  - "internal/hubview/run_test.go and its Loosened-Check trailer: is the change in scope, is the named cause the real one, and does the test still fail when the next dev server does not keep its predecessor's port?"
  - "Size and description: the record caps the change at 1,500 changed lines and two tests, and wants production and test lines stated apart. Measure the diff against that, and check whether any added or changed test or check goes beyond the two tests."
---

Seed focus only; no verdict is implied.
The diff stat at seeding was 1485 insertions and 14 deletions over 32 files.
