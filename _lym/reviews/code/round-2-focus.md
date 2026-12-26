---
round: 2
focus:
  - "In internal/gatecli/farm.go (anchorProvision, rereadAnchorToolchains), lymnet/farmserve/provision.go (openToolchainStream, beginProvision), lymnet/farmserve/runner.go (runRequest), lymnet/farmcaller/provision.go (sendProvision) and lymnet/farmlisten/socket.go (serveClient): does a toolchain the farm cannot keep, by its version's form or because the farm's build lacks its language row, hold back only the tiers of that language, for a farm of an earlier build too?"
  - "In internal/gatecli/farmlanguage.go (farmDependencies): does a language that only another tier names, and not gate.farm.toolchains, ever push a request over farmwire.MaxFrameBytes, whatever order the languages come in, and does the code match the function's doc and docs/gate-farm.md?"
  - "In internal/gatecli/farmattempt.go (runFarmAttempt, the loop over the dependency groups of other languages, and the shared bound defaultFarmDependencies): can the gathering for another language end the run's own farm attempt, and do the rows of internal/gatecli/farmattempt_test.go still check what they say?"
  - "In internal/gatecli/farm.go (farmStatusOf, State.DownReason) and internal/gatecli/farmchoice.go (failPlacement): when a farm refuses one row of a hub and takes another, does `lym gate status` show the refused row and its cause, and does the way forward a failed run prints lead the reader to it?"
  - "In internal/gatecli/farmroute_test.go (checkFarmRunsBeside): is the choice of a tier's dependencies (dependencyToolchain) checked for every language of every row of internal/langtable/languages.yaml, so that a new row is covered with no edit?"
  - "In lymnet/farmserve/peers.go (admitHub) and internal/gatecli/farmleaser.go (listenerLeaser.Farm): when two rows of a hub are kept off by separate entries, is each run told its own row's cause and way forward?"
---

The questions cover the places where one language or row of a hub can affect another's farm runs, and the test meant to cover every row.
