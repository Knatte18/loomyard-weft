---
round: 2
focus:
  - "Tests in internal/gitshim/run_test.go, internal/gitexec/realgit_test.go and internal/shuttleengine/tenter_test.go, with any seam added for them such as internal/gitshim/export_test.go and internal/creelcli/smoke_broker_gitshim_test.go: does any test still hand-write a repository module's behaviour, records or output (the strand broker, its errors, tenting's shim script), against PATTERN-test-stand-ins, and does each rewritten or removed test still hold what it claimed, including that commit -a stages before the hooks run?"
  - "internal/shuttleengine/tentaccount.go and the tenting confinement it builds: what PATH does a tented session, a revived session and a code run end up with, is the pane shell's own PATH kept behind the shim directory, does a revival stack the prefix, and do the doc comments and internal/shuttleengine/doc.go say what the code does?"
  - "internal/gitshim/run.go, a forwarded call holding both a stage and a commit (commit -a): in which refused or failed cases (merge, cherry-pick, revert or rebase in progress, detached HEAD, missing -F file, failing hook, broker refusal) is something left staged, and does the way forward each refusal names stay safe in that state?"
  - "internal/gitshim/read.go and internal/gitshim/run.go: for which command spellings (such as git stage, checkout -t, --track), flags (such as -q), config values (such as core.hooksPath=/dev/null) and environment variables (such as GIT_LITERAL_PATHSPECS) does the shim pass, forward or refuse differently from what git would do and the answer key asks? Check the method that enumerates these forms, not only the named examples."
  - "Instructions lym gives tented agents under contracts/, including contracts/orchrole/role-beams.md and contracts/stencils/shed/shed-template-driver-guide.md: do any still name a git form a tented run is refused, and is each replacement way forward one that works from where the agent runs?"
---

The entries follow the areas the fix round is expected to touch.
