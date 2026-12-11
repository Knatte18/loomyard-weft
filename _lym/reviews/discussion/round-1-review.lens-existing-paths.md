```yaml
lens: existing-paths
outcome: reported
```

existing-paths lens: tracing the existing code paths that write, reset or read what each Decision changes.

**Paths traced, per decision**
- D1: gitkit's hermetic git drops only `protocol.*` entries from the `GIT_CONFIG_COUNT` list today (`internal/gitkit/hermetic.go:105-134`). D1 asks for the `url.*` drop as new work. **Survives.**
- D1/D5: `fabriccli/openprheads.go:50` makes a `PullRequests.List` call and `prreview/head.go:83` a `PullRequests.Get` call. Both reach GitHub through githubclient and lie outside `internal/pullrequest` and `internal/hubissues`, which are the only sources D1 lists for the `github-api` allow list. Read-only calls to the hub's own repositories probably fall under "the reads", but the record never names these two. **Survives, at risk.** This is not a finding, because call-site enumeration is excluded.
- D2: `ForAgent` fills a placeholder only when the policy declares it (`tenting.go:113-148`). `RevivalWrap` (`tenter.go:153`), called from `reedcli/cli.go:137`, `battencli/wire.go:1376` and `areacli/inside.go:273`, calls `ForAgent` with no account in hand. **Breaks.**
- D3: the same three revival paths rebuild the line through `lineInTenter` from the unwrapped stored line. The setting survives only if it is stored inside the line. **Survives, conditionally.**
- D4: every user of `githubclient.CredentialDir` through `hubgeom.SlackMachine`: `slackgeom.go:24-32` (token, socket lock, presence, peers), `slackengine/connection.go:20` (socket lock), `slackcli/hook.go` prompt and reply hooks (presence read and write), `orchengine/prompt.go:46` (presence read), `beamcli/dobbydeps.go:918` (presence read). **Breaks.**
- D4: an older lym on another hub keeps using the old place for the socket lock, presence and peers. D4 migrates only the token cache and `slack.json`. **Breaks.**
- D6: the precedent `watchTenterPolicy` keeps its state in the dobby state file (`tenterpolicy.go:24-58`). **Survives.**
- D7/D8: `slackcli/hook.go` `replyHook` posts to `<shortname>:SLACK` through creel. It is counted by D7, and the once-a-day warning sits on that path. **Survives.**
- D8: the receiver's last-launch record is `RunState.Tented`. It is written by `run.go:786`, `relaunch.go:85` and `accountrelaunch.go:277`, which are Runner launches. Reed, batten and area revivals go through `RevivalWrap`/`revivalLine` and never write it. **Breaks.**
- D8: the orch's tenting is tracked by `orchengine/restart.go:117-126`, not by shuttle's run state. **Unclear.** D8 gives no reading of an orch receiver's "last launch".

**Findings**

1. **BLOCKING · design · `decision-record.md` D4.** A tented orch must open the credential directory, so D4's launch check refuses it, or D4 breaks its Slack hooks.
   - `githubclient.CredentialDir` also holds the Slack presence, peers and socket-lock files (`internal/hubgeom/slackgeom.go:24-32`).
   - The orch's turn hooks run inside its tent. On every prompt and reply they read the presence, and on a terminal prompt they write it (`internal/slackcli/hook.go:132-157`, `:168-171`, through `slackcli/area.go:68-81`).
   - The orch prompt also reads the presence (`internal/orchengine/prompt.go:46`).
   - After D4 the policy must grant the new directory for reading and writing, which covers `slack.json`, so the launch check refuses the start. If it does not grant the directory, the tented orch's Slack presence hooks fail.
   - D4 says only that "A lym process inside a tent never reads the old place" and is silent on these files.
   - Fix: keep the presence, peers and socket-lock files out of the moved directory, or route those hook reads and writes through an unconfined process, and say which in D4.

2. **MEDIUM · design · `decision-record.md` D4 Bound.** A machine with mixed lym versions can run two Slack Socket Mode holders and split presence between two files.
   - D4 moves "githubclient's credential directory" but migrates only the token cache and `slack.json`.
   - The Slack socket lock (`slackengine/connection.go:20`), presence and peers files resolve from the same directory (`hubgeom/slackgeom.go:29-32`).
   - An older lym on another hub keeps taking the socket lock and writing presence at the old place, while the current lym uses the new place.
   - The Bound names only the token cache being rewritten at the old place.
   - Fix: state which files move, and how the socket lock stays one per machine across versions, or keep the lock and presence where they are.

3. **MEDIUM · design · `decision-record.md` D8, receiver rule.** D8 reads a stale `Tented` for any session revived through `RevivalWrap`, so a tented strand's mail can reach an unconfined receiver.
   - `revivalLine` starts a session without tenter, with only a warning, when the switch is on and no tenter is on PATH (`internal/shuttleengine/tenter.go:166-178`).
   - It never updates `RunState.Tented`, which only Runner launches set (`run.go:786`, `relaunch.go:85`, `accountrelaunch.go:277`).
   - Reed resume, batten and area revivals call it (`reedcli/cli.go:137`, `battencli/wire.go:1376`, `areacli/inside.go:273`).
   - The record sits in the worktree's `.lym/shuttle` (`rundir.go:71-74`), where that worktree's tented session can write it.
   - For the orch, tenting is tracked separately by `orchengine/restart.go:117-126`, and D8 does not say which record judges an orch receiver.
   - Fix: name the record D8 reads for each receiver kind, including the orch, and have the revival path update it, or judge the receiver at delivery (for example, its pane process's network namespace).

4. **MEDIUM · design · `decision-record.md` D2.** D2 omits the revival path, which resumes a session with no account in hand and so cannot fill `account_dir`.
   - D2 lists the session launch, relaunch, tenting-switch restart, `lym claude run`, `lym claude login` and code runs.
   - Reed, batten and area resumes replay through `RevivalWrap` → `tenting.ForAgent(tenterPath, boltDir, worktreeRoot)` (`tenter.go:153-178`), which has no account parameter.
   - Under a policy declaring `account_dir`, every reed resume of a tented session either refuses (tenter's `FillPlaceholders`) or needs an account D2 does not say how to find.
   - Fix: name the revival path in D2 and the account it passes (for example, read from the run state or the stored line's `CLAUDE_CONFIG_DIR`).

**Tool calls**
1. Read `hubgeom/slackgeom.go` and grepped the users of the presence, peers and socket-lock files: the manifest showed `CredentialDir` callers but not what else that directory holds.
2. Read `slackcli/hook.go` lines 125-200 and the presence helpers: to confirm the tented orch's hook reads and writes presence.
3. Grepped the GitHub API calls in `openprheads.go` and `prreview/head.go` and the githubclient users: to check D1's allow-list sources.
4. Grepped `hubregistry`, `areacli`, `shedtransient` and `main.go` githubclient uses and the run-state fields: to rule out other API callers and find where `Tented` lives.
5. Grepped the `RevivalWrap` callers and `relaunch.go` `Tented`, and read `runDirRoot`: to trace whether revivals update the last-launch record.
6. Grepped `orchcli`/`orchengine` for tenting records: to find how an orch receiver's tenting is recorded.

I created no throwaway repositories.
