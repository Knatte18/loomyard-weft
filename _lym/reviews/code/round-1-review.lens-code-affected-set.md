```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I checked what depends on it.

## List: per change, the set found

| Change | Set found | Covered? |
|---|---|---|
| `internal/tenting`, `lym tenter`, tenterkit and the go.mod entry removed | Importers, `cmd/lym` dispatch, `PATTERN.md`, cli-cobra, overview, file-length ratchet | Yes. The tent words left are the design drawings, the two retired keys with their tests, and the `docslink_test.go` exemption. |
| gitexec freeze removed (`runAttempt`, `createPacketTraceFile`) | `doc.go`, `planglyph/repo.go`, TestMain, gitrepo-client-boundary | Yes |
| `privateObjectDirEnv` and the environment on merge-tree removed | Other `runCheckedEnv` callers | Yes; all of them still need it |
| `ServerPanes.Bindings` removed | Callers, its subtest, the `internal/reedengine` package doc | **No (F1)** |
| `missingCapabilitySkip` narrowed | `counters_test.go`, `docs/gate-farm.md`, tests that print these reasons | Doc and regexp agree; two alternatives have no emitter (**F2**) |
| `tented_slack_daily_bytes` retired | `creelconfig` test, configengine layers and doc, config-layers pattern | Key covered; its category has no live key (**F3**) |
| Tent sessions gone (`Revival`, `claude-tent`, `cmd/lym` wrapper) | claudeengine resume, prober and doc; `internal/proc` scope and PID namespace | **Partly (F4)** |
| creel fields and codes (`Tented`, `ToParent`, `Receiver`, budget codes), `post --parent` | `client.go`, creelcli and creelengine docs, agent-addressing, `PeerMail`, Slack envelope | Yes |
| farmlisten peer check | `answerRepin`, `peer_other.go`, gate-farm pattern, new socket test | Yes for text. The unreadable-peer case went from refused to allowed, which belongs to the correctness lens. |
| githubclient tent route and `APIURLEnv` removed; `CredentialDir` always migrates | `NewWithBaseURL` callers, `slackgeom.go`, `cache.go`, lym-files pattern | Yes |
| `importNextStep`, `StepAfterRecordCommit`, the landing, beam, loom, machine, peer and orch `Tented` deps | Callers and rule tests | Yes; the build and vet of the core packages printed nothing |
| `internal/autorunfiles` kept | landingshed, `autorunapprove.go`, README, overview | Yes |
| `PATTERN-tent-exits` deleted | `PATTERN.md` index, links to it, the token-file rule moved to `PATTERN-lym-files` | Yes; no link to it is left |
| Commit messages | No trailers on the three commits | No finding; the decision record asks for the PATTERN edits |

No stencil or spec under `contracts` describes removed behaviour.

## Findings

**F1. MEDIUM, `consistency`, `internal/reedengine/doc.go:108`**
- **Summary:** The package doc still describes `ServerPanes.Bindings`, which this diff removes.
- **Evidence:** Line 108 reads "ServerPanes.Bindings lists the live panes of a server listing with their pids, which place a caller by its pane." My search of `docs`, `pattern`, `contracts` and three package docs for `ServerPanes` found no other mention of `Bindings`.
- **Fix:** Delete the line.

**F2. LOW, `consistency`, `internal/gatecli/counters.go:96-97,110`**
- **Summary:** The skip matcher keeps `Landlock` and `user bus`, but no test at HEAD skips with either reason. The change description says the reasons only tent tests gave were dropped.
- **Evidence:**
  - The comment's examples are "an area needs Landlock ABI 9…" and "an area needs the user bus…".
  - Searching test and testkit files at HEAD finds those texts as skip reasons only in `counters_test.go:192-193,215-216,239-240`.
  - `docs/gate-farm.md:772` still tells readers a skip counts when it "names Landlock or the user bus".
  - The base had no emitter outside `internal/tenting` either, so the gap predates this diff.
- **Fix:** Drop both alternatives, their rows and the doc clause.

**F3. LOW, `consistency`, `internal/configengine/layers.go:87-89,428,447` and `pattern/PATTERN-config-layers.md:89-90`**
- **Summary:** `CategoryConfinement` now classifies no live key. The pattern still describes it as a setting in use.
- **Evidence:**
  - The only non-test use outside configengine is the retired entry at `internal/creelconfig/config.go:57`.
  - The pattern says "the key decides whether lym confines the programs it starts, or bounds what a confined one may send out", and lym no longer does either.
- **Fix:** Retire the key under a category that is still used, such as Guard, and remove the category with its rule text and tests. Otherwise, say in the pattern that only a retired key holds it.

**F4. LOW, `consistency`, `internal/shuttleengine/claudeengine/doc.go:466-469,478`, `resume.go:316`, `internal/proc/processscope.go:20-21`**
- **Summary:** These comments explain behaviour by lym-confined Claude sessions or a freezing confinement, and lym now starts neither.
- **Evidence:**
  - `doc.go:478`: "A confined session read from outside its confinement so keeps the state its turns give."
  - `processscope.go:21`: "A confinement that freezes and kills what it starts needs such a child cgroup."
  - Codex's own sandbox does not cover the claudeengine text, which is about Claude's session registry.
- **Fix:** Reword to "a session in another PID namespace", and drop the freeze sentence. I did not establish whether the PID-namespace lookup or `Delegate=yes` still has a user, so I propose no code removal.

## Tool calls

1. `counters.go`, `docs/gate-farm.md` 755-785 and the skip calls in tests: the matcher's current text and its doc were not in context.
2. README's confinement section and the source comments on confined sessions: context held only one-line search hits.
3. A search of `contracts`, `docs` and package comments for wording without tent words: the earlier search output was cut off.
4. A scan for surviving mentions of removed symbols: no such scan had been run.
5. Skip-reason emitters at base and HEAD, `CategoryConfinement` uses, and PID-namespace and `Delegate` uses: needed to tell dead alternatives from live ones.
6. `_lym/landing/summary.md`, the `internal/reedengine` package doc and doc mentions of changed symbols: context held only a condensed summary, and the package doc had not been read.

I created no throwaway repository.
