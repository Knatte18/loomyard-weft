```yaml
lens: forced-edits
outcome: reported
```

Lens: forced-edits. These are the edits the changes force that no card lists.

**Findings**

1. **LOW**, Card 2 (D4, comments): the file comment of `internal/tenting/export_test.go:3` goes stale, and no card lists it.
   - It reads "An agent's confinement creates the Go caches its policy names under that home."
   - Card 2 removes `createGoCaches` and replaces it with the agent cache.
   - Card 2 lists the other comments on the Go caches: the package comment in `tenting.go`, the opening of `grantssections.go`, the `ForAgent` and `forAgent` docs and `internal/shuttleengine/doc.go`. This file comment is the one it misses.
   - Fix: add the file to card 2's Edit, as its file self glyph or as `internal/tenting#ForAgentUnder`, whose file holds the comment.

2. **LOW**, Card 1 (D5, docs): `docs/languages.md` is listed under Extends, but the card's change rewrites existing text there.
   - `docs/languages.md:10` lists a row's groups: "a `files` group, a `gate` group, an optional `plan` group, an optional `session` group,". The tent group has to join that list, which rewrites a line.
   - The section on the session group (`docs/languages.md:102-116`) says the session settings reach "the children of a gate call that runs unconfined". It should also say that a tent setting of the same name wins inside a tented start.
   - Fix: move `docs/languages.md` from Extends to Edit.

3. **LOW**, Card 1 (D5, package doc): `internal/langtable/doc.go:3` lists what a row holds, ending "and the environment settings every agent session of a hub of the language exports". No card adds the tent settings there.
   - Card 1 lists `internal/langtable/doc.go` under Uses only.
   - Fix: move it to Edit on card 1.

4. **MEDIUM**, Card 7 (D4, template default): the template's `writable_roots` default loses two entries. Card 7 updates only `TestLoadConfig_Template` and does not show that the other tests reading that default were checked.
   - Tests that mention `writable_roots` beyond the ones card 7 names, from the pre-read:
     - `internal/sandboxhub/judge_test.go:133`
     - `internal/configreg/configreg_test.go:253`
     - `internal/shuttleengines/codexlaunch_test.go:46,81`
     - `internal/shuttlecli/manifest_test.go:77`
     - `internal/shuttleparity/seats_test.go:118`
     - `codexengine/open_test.go:55,70`
     - `codexengine/command_test.go:36`
   - A test among them that pins the template's three roots breaks under card 7's gate.
   - Fix: card 7's Intent names a repository search, `grep -rn 'lym-agent/go-' --include=*_test.go`, and lists every hit under Edit.

5. **LOW**, Card 2 (D1, policy readers): card 2 rewrites the shipped policy, and three more tests read it that the card neither names nor shows to be unaffected.
   - `internal/sandboxhub/judge_test.go:210`
   - `internal/autorunfiles/agentpolicy_test.go:19`
   - `internal/tenternetdoc/tenternetdoc_test.go:75-79`
   - The sections those tests check (`read_only`, `network`, the account placeholders) do not change between tenter v0.13.1 and v0.15.0, going by the fixture diffs in context. Even so, the card's ImpactSummary claims "every test that stages a tented start's policy" without the readers.
   - Fix: add them to card 2's Uses, or name them in the Intent as readers that stay valid.

6. **LOW**, Card 2 / `TestAgentPolicyLag` (D1, kept text): `internal/tenting/tenting_test.go:705` matches the exact text of the shipped `claude-rm-guard` grant, and `:719` matches `\n  local_tcp: allow`.
   - Card 2 says the copy "takes every key and value" of tenter's fixture while it keeps lym's own comments.
   - If that rewrite reflows the `claude-rm-guard` block or puts a comment between `network:` and `local_tcp`, those two rows fail.
   - Fix: card 2's Intent says those two spans stay byte-identical, or lists `internal/tenting_test#TestAgentPolicyLag` under Edit.

**Checked and found consistent**
- **Callers of the re-signed `ForAgent`, `AgentConfinement` and `tentConfinement`:** `shuttleengine/tenter.go:116,158,569,761`, `claudecli/machine.go:377` and `creelcli/smoke_broker_sandbox_test.go:110,113` (`brokerHub.confined`). All are listed on card 2.
- **Callers of `startTentSession`:** `tenter_test.go:957`. It is listed on card 5.
- **Import cycle:** none of `gateslot`'s direct internal imports imports `internal/tenting`, so card 4's new import makes no direct cycle. Indirect cycles were not checked.
- **Package clauses:** `langtable_test`, `codexengine`, `claudecli`, `creelcli` and `shuttleengine` match the glyph units the cards use.
- **`accountrelaunch_test.go:560`:** this row runs at shim, where no confinement resolves. Its sibling row at `:528` has tenting on but no `BoltDir`, so card 2's old-policy refusal reaches neither.
- **Other tests holding `"$PATH"`:** in `gatecli/tierrun_test.go:352`, `languageconfig/renamecheck_run_test.go:50`, `cardverify/runner_test.go:108` and `driftengine/compare_test.go:94` it is a stub script's text, not a pinned line. Card 5 does not touch them.

**Tool calls made beyond my context**
1. Grep for callers of the re-signed members, tests pinning PATH words, `gateslot` imports and package heads: needed caller completeness beyond the pre-read.
2. Grep for import cycles through `gateslot`'s imports, for other tests staging a policy, and for package clauses: needed the cycle and staging sets.
3. Read `accountrelaunch_test.go:545-580`, the seams of `fixture_test.go` and the setup of the credential test: needed whether the `boltWithNoHostGitPolicy` row resolves a confinement.
4. Read `accountrelaunch_test.go:515-540`, the `quietTentSockets` call sites, `langtable/doc.go` and the headings of `docs/languages.md`: needed the sibling row's setup and the doc text that goes stale.
5. Grep for `"$PATH"` in four other packages' tests and for `TentNames`/`PathPrefix` users: needed whether card 4's and card 5's line changes break tests elsewhere.
