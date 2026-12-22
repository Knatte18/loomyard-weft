```yaml
lens: code-scope
outcome: reported
```

Task: review the diff's trace to the goal points of the decision record, as lens code-scope.

**List: decisions.** The record's `## Goal` is the answer key. It has no `Added after Discussion` entries.

- **G1**, remove the wrap around each session (`shuttleengine`, its engines, `shuttleengines`): built by C1, C2.
- **G2**, remove the account and login placeholders (`claudecli`, Claude engine): built by C3.
- **G3**, remove the tent's use in `beamcli` and `websterengine`: built by C4 for `beamcli`. `websterengine` has no changed file and the `tent` greps show nothing in it, so nothing was left to build there.
- **G4**, remove `shuttle.tenting` and retire it as other keys are: built by C5.
- **G5**, a session starts, resumes and logs in as with `false`: built by C1, C2, C3. The base's `Renew` returned nil unless tenting was on, so removing the dobby's renewal changes nothing there.
- **G6**, delete from `internal/tenting` only what this cut leaves unused: built by C6.
- **G7**, keep what protects without a tent: nothing in the changed files removes it. The language table lost only its `tent:` blocks.
- **G8**, delete tests, docs, PATTERN, contracts and stencil passages on the removed part: built by C11, C12, with one leftover (finding 1).
- **G9**, no test that something is gone beyond the retired key's load: held. The added tests and rows cover the key's load or behaviour that remains.
- **G10**, research and benchmark records stay: held. No file under either directory is in the diff.

**List: changes.**

| Change | Traces to |
|---|---|
| C1 Launch wrap, check start, restart on switch, account links | G1, G5 |
| C2 `shuttleengine/revival.go`, reed's `SetRevival` signature, the two installers | G1, G5 (an old stored line must not start a tent) |
| C3 Confined config directory, stand-in login, renewal, `lym claude run` wrap; read of old `claude-tent` transcripts kept | G2, G5 (the base already read those directories) |
| C4 Dobby's policy watch, budget alerts, renewal, creel restart | G3, all gated on tenting on at the base |
| C5 `RetiredKeys["tenting"]`, `lym shuttle tenting-set`, status bar and hub view switch | G4 |
| C6 `internal/tenting` cut, shipped policy, agent cache, `langtable` `tent` block | G6, forced by C1 |
| C7 creel judges every receiver untented, new way forward | Forced by C1, which removes the `Tented` launch record it read |
| C8 Orch watcher restart, `OutsideTenter`, link notifier | Forced by C1 |
| C9 reed `ScopeRequired`, `Warning`, socket probe | Forced by C1 |
| C10 `dotgit.ProgramPaths`, `githubclient` old-place list, `lymdirs` names, `lymbin` helper | Forced by C1 and C6, which removed their only callers |
| C11 Tests and recordings | G8 |
| C12 Docs, specs, stencils, PATTERN entries, GUI mock-ups | G8 |
| C13 `sandboxhub` `toolEnvNames` rename | Forced by C6, since the policy it was named after is gone |
| C14 Example texts now name a peer approval (`stopclass`, `boardengine`, answerer stencil) | G8, stated in the change description |

No change traces to nothing, and no goal point is unbuilt.

**Findings**

1. **LOW, `scope`**, `internal/sandboxhub/configrules.go:81`: the sandbox's confinement rule was written for `shuttle.tenting` and stays although no write can reach it any more.
   - `ruleConfinement` (line 82) prints "only set to its most confining value, on, and never unset" in the verb's help.
   - `judgeKey` (line 143) and `confinesMost` apply it, and `confinesMost` accepts only the boolean `true`.
   - The one key still in that category is `creel.tented_slack_daily_bytes` (`internal/creelconfig/config.go:59`), a byte count. `judgeConfigWrite` refuses the whole `creel` module before `judgeKey` runs.
   - The diff removed the three `TestJudge` rows that covered the branch, so it is now untested as well. The commit trailer of `a623dc346` says "no key a sandbox may write is of the confinement category".
   - Fix: delete `ruleConfinement`, its entry in `configRules`, the branch in `judgeKey`, `confinesMost` and the matching line in the package's `doc.go`. A confinement key then falls to the category rule, which refuses it.

**Checked and not raised**
- `RefusalOperatorApproval` has no producer left. The change description declares that it stays, and the record's deletion bound names only `internal/tenting`.
- `tenting.CodeStoreEnv` has no setter left, but `InCodeStore` still has a caller in `internal/fabriccli/tented.go:33`. The record leaves such remains for later.

**Tool calls** (5, no throwaway repository created)
1. The `beamcli` diff and the base's `loginrenew.go`: my context held only a summary, not whether renewal ran with tenting off.
2. Commit `9511b9fc4`, the added tests, the added files and the base's `transcriptread.go`: the stencil commit's hunk and the list of added tests were not in context.
3. A changed-file listing, which failed on a pathspec error, with a grep for `CodeStoreEnv` setters: neither was in context.
4. The changed-file listing again, corrected.
5. The `sandboxhub`, `dotgit`, `boardengine` and `languages.yaml` hunks: context held only a summary of them.
