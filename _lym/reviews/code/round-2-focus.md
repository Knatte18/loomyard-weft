---
round: 2
focus:
  - "internal/tenting/readprobe.go (readTargets, readableOf) and internal/shuttleengine/tentcredentials.go (resolveTentCredentials, paths): does the probe name every token file a tent could read when the checking lym cannot list the credential directory (a lym inside a closed area, which is granted only the area token directory), when a read root is a symlink, and when XDG_CONFIG_HOME or GH_CONFIG_DIR is relative?"
  - "Where the credential directory is placed (githubclient.CredentialDir, standalonestate.UserConfigSibling, lymdirs.CredentialDirName): does it satisfy the Machine-wide state rule of PATTERN-lym-files, which puts state a confined session must not reach under the per-user lym state directory? The pattern entry outranks the record's D4 where they differ. Do the doc comments, docs/slack-app.md, the tests and _lym/landing/summary.md name the same place as the code?"
  - "internal/areacli/gitcredential.go (answerGitCredential) and any other caller that reads a token: does a lym process carrying the tent mark read no token, as D5 asks, and does any refusal it prints name a way forward that applies inside the tent?"
  - "internal/githubclient/credentialdir.go (oldPlaceTokenNames, migrateTokenFile): what happens to a token file or area-token directory at the old place that is a symlink, and to a move across filesystems? Is any token content left readable and unprobed, or any refusal left with no way to clear it?"
  - "_lym/landing/summary.md: do its list of callers that log a warning when the migration fails (compare cacheDir in internal/githubclient/cache.go) and its blast radius line match what the diff does and can break?"
---
