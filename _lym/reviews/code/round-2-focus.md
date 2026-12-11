---
round: 2
focus:
  - "internal/gatecli (tenting.go codeRunConfinement and resolveConfinement, run.go, redfirst.go, redfirstcheckout.go, cardverify.go): for each place a tier command or build step runs, including a plain worktree's call and the red-first base checkout, does the confinement's worktree placeholder and check start name the tree the command actually runs in? Does a temp checkout resolve whatever tenting.ForAgent needs, such as the git common directory?"
  - "internal/tenting/tenting.go Line and its callers (cardverify runLine, driftengine runStep, languageconfig RenameCheckRunnerWithEnv, and the gate's own tier env): does every variable lym sets or removes for a wrapped child, such as LYM_GATE_SLOT, GOFLAGS, a drift step's env, env-module variables and the build-server switches, reach the program inside tenter? Is quoting and ordering of assignments and removals correct, is the unconfined form unchanged, and do the docs in internal/shuttleengine/doc.go and on RenameCheckRunnerWithEnv match the behaviour?"
  - "internal/driftengine/capture.go RunCapture: when the confinement cannot be resolved, what state have the live baseline and the capture record been left in, and how many tenter check starts does one capture make?"
  - "internal/shuttleengine/tenter.go CodeRunConfinement and its refusal paths, including internal/languageconfig/renamecheck.go and websterengine CheckRenameTooling: does each refusal name the real cause and end in a way forward that applies to it?"
  - "internal/shuttleengine/tenter.go codeRunConfinement when tenter reports the namespaces layer not enforced: what happens to the wrapped program on a timeout or cancel, and is the behaviour either refused or stated in the docs?"
  - "Tests for the confinement wiring (internal/hardencli, internal/gatecli, internal/loomcli): would a test fail if a call site dropped the confinement or ran on past a resolver error?"
  - "_lym/landing/summary.md Merge danger section: do the door and blast radius match what the diff changes, including the meaning of shuttle.tenting and every step now run under it?"
---
