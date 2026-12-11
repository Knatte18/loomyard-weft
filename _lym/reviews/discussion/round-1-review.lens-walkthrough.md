```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each Decision's mechanism end to end on one concrete case and checked the end state against the Decision's purpose.

**Decisions walked**
- D1, git from a tent: the hub origin `https://github.com/Knatte18/loomyard.git` is rewritten by the env `insteadOf` to the `github` route. lym's own origin readers go through go-git `RemoteURL`, which reads the raw config, so `ParseOwnerRepo` still parses. **Held.**
- D2, gate llm-tier code run from a session on numbered account N: the run's nested tent loses `CLAUDE_CONFIG_DIR`, so its Claude sends the default account's token while `account_dir` is N's. **Broken** (F2).
- D3, a tented session's line: wrapped by `lineInTenter` with the variable set inside. **Held.** For code runs the variable must also go in through each wrap site's `LineWithEnv` env list; the record leaves that to the plan.
- D4, move then launch check for a tented orch: the presence, peers and socket-lock files share the moved directory. The orch's reply hook inside the tent can no longer read presence. **Broken** (F1).
- D5, tented `prreview` head lookup: origin is read raw, the base URL comes from the env, no token is read. **Held**, assuming `pullrequest`'s reads cover `PullRequests.Get` and `PullRequests.List`. I could not check that within the tool budget.
- D6, a `budget` line goes through the `Notice` seam and the Slack knock-off path with one offset per destination. **Held.**
- D7, a tented orch posts to `<shortname>:SLACK`: it can sign as a program and skip the count. **Broken** (F3).
- D8, a tented orch posts to an untented strand: the same program claim takes it outside the rule. **Broken** (F3).
- D9, `lym selfreport create` with `LYM_TENTED` set refuses before any GitHub call. **Held.**
- D10, a board note filed in `closed-area`. **Held.**

**Findings**

**F1 — BLOCKING, design. D4, and D7's reply-hook step.**
Moving githubclient's credential directory takes the Slack presence, peers and socket-lock files with it. D4's check then refuses any tent that can read that directory, so a tented orch's turn-end reply hook cannot read presence and posts nothing to Slack. D7's once-a-day warning is never reached.
- `internal/hubgeom/slackgeom.go:24-32`: `SlackMachine` puts `TokenPath`, `SocketLockPath`, `PresencePath` and `PeersPath` all in `githubclient.CredentialDir()`.
- `internal/slackcli/area.go:68-69`: `hubPresence` reads `geom.PresencePath`.
- `internal/slackcli/hook.go` (`replyHook`): returns "reading the presence failed" before `client.Post`.
- D4 migrates only "those two files" (the token cache and `slack.json`). The other three move to the new place silently, so a lym binary older than this change on another hub of the machine keeps its Slack socket lock at the old place.
- The record never says whether presence leaves the credential directory, or how a tented hook reads it.

**F2 — BLOCKING, design. D2 (code runs) with D1's `env.keep`.**
A gate code run started from a tented session re-enters tenter with only the gate's own env entries.
- `internal/gatecli/tenting.go` (`confinedEnv`): re-sets the hub env module's entries, the tier's entries and the slot variables, nothing else.
- `internal/tenting/tenting.go`, `LineWithEnv`: "tenter passes on only the variables its policy keeps".
- D1's `env.keep` does not list `CLAUDE_CONFIG_DIR`.
- `internal/shuttleengine/claudeengine/doc.go:246`: the env module's `CLAUDE_CONFIG_DIR` never reaches a Claude launch.

So the Claude an llm-tier test starts reads `~/.claude`'s token, while D2 passes `account_dir` as the session's numbered account. The `anthropic` route's `authorization_tokens` pin then refuses every request. `doc.go:241` says every launch runs on a numbered account, so this is the common case, and D2's stated rationale ("llm-tier tests that start Claude") is not met. The same channel question applies to D3's `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` for code runs, which the record does not route through the wrap sites' env lists.

**F3 — BLOCKING, design. D7 and D8: "Posts of lym's own programs … are not counted" and "Mail from lym's own programs … is outside the rule".**
creel takes a program claim from an orch's pane at its word.
- `internal/creelengine/identity.go:76-84`: `if !isOrchName(pane.Name) { refuse }; return ProgramSender(program)`.
- The claim goes through the Go client API (`identity.go`, `Claim.Program` comment). A tented orch can build and run a small Go client inside its tent and sign as `<shortname>:LOOM`.
- Its Slack posts then escape D7's byte budget, and its mail to an untented strand escapes D8.

The record judges "lym's own programs" by the identity creel resolves, and for an orch pane that identity can be set by the sender. Neither Decision bounds this.

Tool calls (6):
1. `creelengine/identity.go` 36-140, `hubgeom/slackgeom.go`, the hook's presence lines: the manifest named `resolveSender` and `slackgeom` only by line lists, without the claim branch or the file paths.
2. `slackcli/area.go` presence functions, `CodeRunConfinement` callers, `CLAUDE_CONFIG_DIR` sites: needed to trace the hook's read path and the code-run env, one hop beyond the manifest.
3. `gatecli/tenting.go` and the `LineWithEnv`/`Argv` call sites: needed to see which env a code run re-sets inside tenter.
4. `prreview/head.go` and `fabriccli/openprheads.go` calls, githubclient construction: needed to check D5's route against GitHub callers outside `pullrequest` and `hubissues`.
5. Remote-URL readers, plus a git check of `insteadOf` against `remote get-url`, `config --get` and `ls-remote --get-url`: confirms the env rewrite applies to `get-url` and `ls-remote --get-url` but not to the raw config.
6. `gitrepo.RemoteURL` and `ParseOwnerRepo`: confirms lym's origin reads go through go-git's raw config, so the rewrite does not reach them.

Throwaway repository created and removed: `.scratch/gitcheck-walkthrough`.
