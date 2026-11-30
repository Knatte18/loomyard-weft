---
round: 2
focus:
  - "internal/gatecli/pair.go (startFarmListener, ensureFarmToken) and internal/farmlisten: after the token file is removed and pair runs again, which token does the serving listener accept, and does the printed command match it?"
  - "internal/gatecli/pair.go (startFarmListener): can pair answer ok while the listener failed to bind, refused to start or lost to another listener, also when two pair runs are close together?"
  - "internal/gatecli/farm.go (liveListener), also used by pair.go: after a crash or reboot with a reused pid, what do lym gate status and pair report and do?"
  - "internal/gatecli/farm.go (runFarmListen) and pair.go: do both readers of the farm token file accept the same set of tokens?"
  - "internal/farmserve (pairings.go, serve.go, dial.go): what happens with one corrupt stored pairing beside good ones, with a stale or reused pid file, and with a received candidate list that is empty or malformed?"
  - "internal/gatecli/pair.go (renderInstallProgram, keepFarmServer): what runs and what is stored when the install fails, or when a deploy replaces lymfarm between hashing and copying?"
  - "Repository rules across the whole diff: is any command line, path name or on-disk format declared twice, spelled as a literal where a named constant exists, or absent from the list its PATTERN background keeps?"
  - "Tests of the pair command, the desktop shortcut, the farm frame types and candidate storage: would each fail if the behaviour it covers were broken, with expected values taken from literals rather than the code under test?"
---

The entries follow the areas the round 1 findings clustered in: the listener and its token, repository rules and test coverage.
