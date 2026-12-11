---
round: 3
focus:
  - "Inside a closed area, lym's config directory (~/.config/lym, since the area keeps HOME and drops XDG_CONFIG_HOME) is not listable: internal/areaengine/grants.yaml grants only {lym_config}/machine.json there. Does oldPlaceTokenNames in internal/githubclient/credentialdir.go, and through it OldPlaceTokenFiles and resolveTentCredentials in internal/shuttleengine/tentcredentials.go, still let a tented launch, code run or revival inside an area reach the area token probe instead of refusing on the denied listing? Is any old-place token file left both readable and unprobed?"
  - "When the old place cannot be listed, does migrateCredentials in internal/githubclient/credentialdir.go stop logging ErrCredentialMigration on every resolve inside an area? Its callers are hubgeom.SlackMachine, areacli's lymCredentialDir, cmd/lym installAreaSeams and resolveTentCredentials."
  - "Does a test in internal/shuttleengine/tentcredentials_test.go (TestCheckStart_RefusesATentThatCanReadCredentials) make the old place unlistable along with a readable area token, and expect the refusal to name the area token directory and file? Does TestCredentialDir_UnreadableOldPlace in internal/githubclient/credentialdir_test.go still check what its name says?"
---

The first two entries ask about the one open design question: a lym inside a closed area whose old config place it cannot list.
The third asks whether the tests pin that case.
The two open decision items, the missing docs/tenter-network.md and the revival test seam, wait on the run's parent and need no fresh review question.
