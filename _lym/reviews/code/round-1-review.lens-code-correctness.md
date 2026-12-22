```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over `5afef6179..HEAD`. I traced each changed function or branch with concrete inputs and report wrong results, lost errors and inconsistent states.

**Functions and branches traced**

| Function / branch | Case run | Result |
|---|---|---|
| `shuttleengine.Revival` | Empty line: `Unwrap` returns it unchanged, the filter gets `""` | correct |
| `shuttleengine.Revival` | Wrapped line with a trailing `; … exit`: the wrap goes, the tail stays, then the filter runs on unquoted text | correct |
| `shuttleengine.Revival` | Unclosed quote: line returned unchanged. No older build wrote that shape | correct |
| `shuttleengine.Revival` | Nil filter: would panic, but both installers (`battencli/wire.go:1382`, `reedcli/cli.go:131`) pass one | correct |
| `orchengine.RevivalFilter` inside it | `orch.yaml` does not load: logs and strips the argument | correct |
| `reedengine.revivalCmd` | Nil rewrite; empty `ResumeCmd` falls back to `Cmd` | correct |
| `Runner.prepareLaunch` | `Prepare` fails: wrapped error, empty launch. Success with and without `EndsWithSession` | correct |
| `Runner.Open` | `OpenLaunch` fails: returned, no strand. `AddStrand` fails: session directory removed | correct |
| `relaunchForReprompt` | `Prepare` fails: returns before a strand is added or the record updated | correct |
| `StopStrand`, `stopRecorded` | No run record: strand removed, that error returned. Record write fails: strand untouched | correct |
| `Wait`, `finalize`, `readLoadTurn` | API-error turn end with the login branches gone: falls to the ordinary retry | correct |
| Codex `readyHome` | No board directory; missing writable root: same path as an unconfined launch at the base | correct |
| `claudecli.runOperatorSession` | `login` with no login; `run` on an account without one: launch goes unchanged to `startOperatorSession` | correct |
| `shuttle.LoadConfig` with `tenting` | Default layer (true, false, `shim`, a map), worktree, local: all load | correct |
| `shuttle.LoadConfig` with `tenting` | Machine layer: `ValidateMachine` would refuse it, but the layer applies only to a module with a machine-category key. Shuttle has none, so the file is not read | correct |
| `claudeengine.addAccountConfigDirs` | Registry read fails: logged, `default` still added. State directory unresolved: one warning, loop ends | correct |
| `creelengine.judgeSenderTented`, `senderTented` | Non-Linux; namespace unreadable; other namespace; own namespace with pane told, and with pane untold | correct |
| `judgeReceiver`, `refuseTentedReceiver` | Listed strand; unlisted hub orch; program name; failed strand listing (error returned, nothing posted) | correct |
| `tentedReceiverWayForward` | Sender is the hub's orch: relaunch. Sender is a beam's orch or a task strand: post to the hub's orch, which `refuseTentedMail` lets through | correct |
| `refuseTentedInject` | Receiver is an orch of the hub: names a post, which passes | correct |
| `acceptMachine` path (`machineinbound.go`) | Tented mail with `readStrands` failing: error, no record. Repeat of a held message: held id answered before the drop | correct |
| `hubTenting.SlackDailyBytes` | Per-user state directory unresolved: post refused with that error, empty budget path never used | correct |
| `dobbyengine.keepLogins` | `Accounts` fails: error returned, interval already advanced as before. State read fails; zero login end; failed post left unrecorded | correct |
| `beamcli.hubLogins`, `primeTick` | No account keeper: zero deps, `keepLogins` returns nil | correct |
| `barStatePushes`, `PushBarState`, `composeBarState`, `sameBarState` | Nil `pushed`; one changed field; failed global set keeps the old values | correct |
| `bindingArgvs` | All click flags false, and all true: argument order matches the remaining parameters | correct |
| `reedcli` `resume`, `remove` | `Resume` error; detached remove of a strand already gone | correct |

**Findings**

None. No traced case gave a wrong result, a lost error or an inconsistent state.

**Not settled, for the handler**

- **Older tented pane lines:** I did not confirm whether the line inside an older wrap sets `CLAUDE_CONFIG_DIR` to the `claude-tent/<account>` directory. If it does, `Revival` replays it outside tenter on a stand-in login, and the session cannot log in. At the base with the switch off, `reviveLine` also only unwrapped and filtered. So this matches "as today with `shuttle.tenting` `false`" either way. The change description's claim that such a line "is revived without the wrap" would then be true, but the session would not work. The place to check is the base's `claudeengine/accountenv.go` and `tentaccount.go`.
- **Not read:** the last call's output was too large and I had no calls left. That leaves the `hubview`, `githubclient/credentialdir.go`, `dotgit` and `sandboxhub` code diffs, `receive.go`, `server.go`'s `resolve` and `paneOfPeer` untraced here. The reed and daemon diffs were cut at a line limit, so `logUncappedPane`, `claudeengine/resume.go`, `accountenv.go`, `apierrorretry.go`, `accountrelaunch.go` and `crashresume.go` were not re-traced either.

**Tool calls (6)**

1. `creelengine/tenting.go` and `creelcli/tenting.go` in full: my context held only a summary of the new judgements.
2. Reed diff with context: only described in the summary; output saved to a file.
3. Dobby, orch, Claude engine and relaunch diffs with context: same reason; output saved to a file.
4. Read of the saved reed diff.
5. Read of the saved daemon diff.
6. Creel callers and the hubview, githubclient, dotgit and sandboxhub diffs: one hop beyond the manifest. Only the opening part, from `machineinbound.go`, was visible.

I created no throwaway repository.
