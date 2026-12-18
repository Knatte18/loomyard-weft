---
round: 1
focus:
  - "The new leaf kit that TestMain files import: does its import closure hold as few lym packages as possible, and does it still import lymdirs, fsx, logger, lymcwd, lock or proc without need?"
  - "internal/testkit/tmuxkit/tmuxkit.go shrank by about 500 lines: is everything moved intact, with no test cut or weakened, and do tmux-starting tests still start a real tmux server?"
  - "Every testmain_test.go that changed: does each keep its own shared setup (the bound says only imports move), and does any package that uses no tmux still import tmuxkit?"
  - "Call-site coverage: does any test package still import tmuxkit without using tmux, or any TestMain miss the switch to the leaf kit (grep every testmain_test.go and other test files)?"
  - "The change description: does it name, for each of the 13 closure packages, how many tested packages a change reaches before and after, and are the figures measured on the changed import graph?"
  - "pattern/PATTERN-test-isolation.md, PATTERN-test-speed.md, PATTERN-lym-files.md, PATTERN-child-processes.md and PATTERN-network-module.md: do the edits match the code as landed, and are the declared PATTERN changes all present?"
  - "Commit messages and any departure from the decision record's Goal: is each departure stated, and are comments in the changed Go files compliant with the repository's comment conventions?"
---

Seed focus for round 1, set from the decision record's Goal and the diff stat. The record has no Rulings section.
