---
round: 2
focus:
  - "internal/gatecli/farmssh.go, farmSetupScript step 4: on a farm whose root-mode server left a tmpfs at the RAM root without the farm user's uid= option, does the script drop and remount it before anything changes its owner, so the farm user's server can use the trees, builds and Go cache stores?"
  - "internal/gatecli/farmssh.go, farmSetupScript step 4: does the process kill match every root farm server the start script can exec from the install directory, including the previous-server binary, so none keeps the install directory's lock?"
  - "internal/farmserve/namespace_integration_linux_test.go, TestRunnerNamespacesAndMounts and TestRun in serve_test.go: does a run-level test show the tree and build stores masked from a run, and does pattern/PATTERN-gate-farm.md's claim about the namespace tests hold as written?"
  - "internal/gateslot/doc.go, internal/farmserve/language.go, docs/languages.md and internal/farmlisten/state.go: does any comment or doc still say the farm installs packages it lacks, when the server only logs a lacking package and serves?"
  - "_lym/landing/summary.md, Merge danger: does the door call match a diff that changes what gate.farm.ssh means, the ProvisionState frame other builds read, and the farm machine's root login state?"
  - "internal/farmserve/probe.go, ProbeMachine: does a test fail if ProbeMachine stops running its never-root check?"
  - "internal/gatecli/farmssh.go, farmSetupScript step 3: does the installed-package check treat a package left only with its config files as lacking, as the farm's installed-package reader does?"
  - "cmd/lymfarm/main.go, serveCommand and LimitCoreDumps: when the production server starts under a hard core limit below 1, does it fail at once with its own cause, or do its runners fail later on a message that does not name the limit?"
  - "The commits of the range that edit TestServerReusesItsRAMRoot: does a Loosened-Check trailer name each assertion the range removed from it, with a measured cause?"
---

The entries restate the sites round 1 found open, so a fresh reviewer settles each from the code as it stands.
