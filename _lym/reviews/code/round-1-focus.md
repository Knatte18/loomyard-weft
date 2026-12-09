---
round: 1
focus:
  - "internal/gitrepo/pushround.go: does one round send every owed branch of a repository in a single git push, and does a ref the remote refuses get retried alone or next round without holding back the other refs?"
  - "internal/gitrepo/pushround.go and internal/runpusher/run.go: are the round's locks, queue and timer free of races, lost wakeups and leaked goroutines when pushers join, leave or stop mid-round?"
  - "internal/runpusher/run.go and start.go: does an immediate push for a landing or teardown join or start the round instead of opening its own connection, and is its result still returned to the caller, including on failure?"
  - "internal/runpusher/run.go: is the round window kept to detached pushers only, with the interval still short (about 1-2 minutes) and fabric.push_interval_s keeping its meaning?"
  - "Records-repository and code-repository pushes: are the two kept in separate pushes per remote, and is a branch that is neither owed nor changed left out of the refspec list?"
  - "Tests (pushround_integration_test.go, run_test.go, start_test.go): is there one test showing several owed branches of one repository going out in one push per round, and do changed tests in run_test.go and start_test.go keep their old assertions?"
  - "PATTERN.md, pattern/PATTERN-pair-remote.md, internal/gitrepo/doc.go, internal/runpusher/doc.go: do the docs and declared PATTERN changes land and match the code, and does any added text name the tooling that wrote the change?"
---

Seed focus from the decision record's goal: gather pushes per hub into one `git push` per remote repository per round.
