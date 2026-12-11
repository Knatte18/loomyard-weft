# Relevant files

- `internal/shuttleengine/tenter.go` `guardedPaths`, `CodeRunConfinement` — the launch check D4 extends and the code-run path D2 fills
- `internal/tenting/tenting.go` `ForAgent`, `DeclaredPlaceholders`, `InsideEnv`, `PolicyFingerprint` — placeholder filling and the tent mark
- `internal/githubclient/cache.go` `CredentialDir`, `cacheDir` — the credential directory D4 moves
- `internal/gitexec/confine.go` `confinedArgs` — host-side git pins passed as `-c` flags, beside the policy's `GIT_CONFIG_COUNT`
- `internal/slackcli/hook.go` `replyHook`, `fitReply` — the orch's turn-end reply reaches Slack as a creel post, which D7 counts
- `internal/dobbyengine/knockoff.go` `KnockOffDeps`, `SlackReach` — the Slack seam and button D6 uses
- `internal/lymdirs/dirs.go` `TenterConfigDirName` — where lym's directory names live, D4's new one included
- `internal/creelconfig/config.go` — creel's hub-wide module, where D7's key goes
- `internal/pattern/check.go` `MaxEntryTextChars` — the PATTERN rule text cap
- `pattern/PATTERN-closed-area.md` — no hub daemon from a tent
- `pattern/PATTERN-agent-addressing.md` — creel and Slack rules D7 and D8 change
- `pattern/PATTERN-github-auth.md` — githubclient as the one GitHub auth path, which D5 keeps
