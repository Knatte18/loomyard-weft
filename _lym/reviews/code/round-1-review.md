---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelengine/slackpost.go:23
    summary: The diff writes the knock-off phrase as a second literal in creelengine's slackKindPhrases, while slackengine.KnockOffPhrase already names it, against PATTERN-code-conventions' named-constants rule.
    fix: "Declare the operator post words once in internal/creelengine/slackpost.go (package creelengine) as exported constants: OperatorMarker = \"[operator]\" in place of the unexported operatorMarker, plus KnockOffPhrase = \"knock-off\", HeldPhrase = \"held\", ReleasedPhrase = \"released\", MergeReadyPhrase = \"merge ready\" and SplitReadyPhrase = \"split ready\". Build slackKindPhrases from them with strings.Fields (for example strings.Fields(KnockOffPhrase)), so no phrase stays a literal there. In internal/slackengine/knockoffmention.go (package slackengine), set OperatorMarker, KnockOffPhrase, HeldPhrase, MergeReadyPhrase and SplitReadyPhrase to the creelengine constants. slackengine's production code already depends on creelengine transitively (go list -deps ./internal/slackengine lists it) and creelengine does not depend on slackengine, so the direct import makes no cycle. Every reader (dobbyengine knockOffPrefix, reportengine operatorWaits, the relay) keeps going through slackengine's names unchanged."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/slackengine/knockoffmention.go:40
    summary: The relay's mention check reads only the new prefix, so an `[operator] severe halt` line from an orch session or dobby still on the old text during the upgrade reaches Slack without notifying the operator.
    fix: "In internal/slackengine/knockoffmention.go declare an unexported legacyKnockOffPrefix = OperatorPostPrefix + \"severe halt \", with a doc comment saying a sender on an earlier build or role text still opens a knock-off with it. In knockOffHeader, when strings.CutPrefix(firstLine, KnockOffPrefix) does not match, try legacyKnockOffPrefix before returning false. Add one row to TestOutboundRead_KnockOffPostMentionsTheOperator in internal/slackengine/knockoffmention_test.go: a body \"[operator] severe halt task Plan-Write/9: halted\" is posted with the operator mention. In internal/creelengine/slackpost.go keep {\"severe\", \"halt\"} in slackKindPhrases as a legacy entry, commented the same way, so such a post's Slack-post event still carries its slug. The digest stays as the change description decided."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:48
    summary: The blast radius `dobby` covers less than the diff can break. The diff also changes the relay's operator mention, creel's slug reader, the digest's waits, the hub event kind and the orch's role text, so a wrong change stops knock-offs from reaching the operator on Slack.
    fix: "Change the line to `**Blast radius:** autonomy`, the one word that covers the dobby's posts, the relay's mention, the orch's role text and the event record together."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/state.go:210
    summary: When both keys hold a memory, adoptLegacyKnockOffs keeps knock_off and drops severe. The only way both are set is an older build rewriting severe after this build wrote knock_off, which the older build keeps as an unknown key. So the fresher memory is dropped, and its chases and posts repeat after a re-upgrade.
    fix: "In adoptLegacyKnockOffs in internal/dobbyengine/state.go, assign run.KnockOff = run.LegacyKnockOff whenever the legacy memory is not empty, dropping the knockOffEmpty(run.KnockOff) condition. Change the doc comment line 'A run whose KnockOff already holds a memory keeps it.' to say that the memory under severe wins, since only an earlier build writes it once this build has run. In the subtest at internal/dobbyengine/state_test.go:52, extend the written record with a knock_off memory holding a post of key Old/1, and assert that ReadState returns only the Build/1 post. Unverified: that no other writer sets both keys; the readers and writers I read all go through ReadState and UpdateState."
---

### [BLOCKING] Knock-off phrase repeated as a literal in creelengine

**Location:** `internal/creelengine/slackpost.go:23`

**Issue:** `slackKindPhrases` holds `{"knock-off"}` as a literal, and `slackengine.KnockOffPhrase` (`internal/slackengine/knockoffmention.go:22`) is a second declaration of the same word.
PATTERN-code-conventions says a name that can go stale is one named constant, never a repeated literal.
This rename shows the cost: the producer, the relay, creel's reader and the digest each had to be changed by hand, and the board entry had to spell out that they change together.
The duplication was already there at the base (`{"severe", "halt"}`), but this diff writes the literal anew.
creelengine cannot import slackengine, because slackengine already depends on creelengine.
So the one declaration belongs in creelengine, and slackengine refers to it.

### [MEDIUM] Old-prefix posts lose the operator mention during the upgrade

**Location:** `internal/slackengine/knockoffmention.go:40`

**Issue:** `knockOffHeader` matches only `[operator] knock-off `, and the outbound mention depends on it (`outbound.go:212-213`).
Two senders can still write `[operator] severe halt <slug>:` after this change lands:
an orch session whose role text was rendered by the old watcher (`internal/orchengine/watcher.go:210` renders it from embedded bytes), and a dobby on a machine not yet upgraded.
Their knock-offs reach Slack with no mention, so the operator's phone stays silent for exactly the stop that waits for them.
The board entry asks that persisted names keep reading under their old names.
The relay line is not persisted, but the same transition reasoning applies to it, and the change description addresses only the digest's old texts.

### [MEDIUM] Merge danger blast radius names too little

**Location:** `_lym/landing/summary.md:48`

**Issue:** The `## Merge danger` section gives the blast radius as `dobby`.
The diff also changes the Slack relay's mention check, creel's Slack-post slug reader, the digest's operator waits, the hub event kind that other machines' records carry, and the orch's role text.
If any of these is wrong, the operator stops being notified of knock-offs, which reaches past the dobby.
The `one-way` door is right: the state key and event kind are formats another binary reads.

### [LOW] Legacy memory loses to a stale knock_off memory after a rollback

**Location:** `internal/dobbyengine/state.go:210`

**Issue:** `adoptLegacyKnockOffs` moves the `severe` memory into `KnockOff` only when `KnockOff` is empty.
This build always empties `severe` before it writes, so both keys are set only after an older build ran on the record.
The older build updated `severe` and carried `knock_off` forward untouched as an unknown key (`internal/state` keeps unknown nested keys).
In that case `severe` is the fresher memory, and keeping `knock_off` repeats chases and posts the older build already made.
Each repeat costs at most one post or chase.

## Rejected

- Unrequested scope in `runstall.go`, `stopstall.go`, `waitreminder.go`, `loop.go`, `piecer.go`, `config.go` and `gatehold.go`: every hunk there is a rename of an identifier, comment or log text, with no change in behaviour.
- Loosened assertions in the two test-fix commits: against the review base, each expected string is the old one with `severe halt` replaced by `knock-off`, with the spacing unchanged.
- A settlement-table meaning change: the `ActionKnockOff` row keeps the verdicts `none`, `none`, `lym` with unread `off`, and `knockOffHaltAtRow` keeps the value 3. The diff adds no level comparison outside `internal/stopclass`.
- The stopclass action name `severe-post` needing a legacy reader: no record field or string conversion persists or parses a `stopclass.Action`.
- Leftover `severe` hits: "most severe first" in the retro stencil, retro CLI, retro engine, overview and lenses template, `severityOrder` in shedadapters and "silent and severe" in a bouncer test all order or describe severity and never name the stop. The legacy state key and event kind are deliberate.
- D7 wording: `role-autonomy.md:17-18` and `:192-193` say that at `full` an `orch` cell, and a board call no row names, is taken without asking and reported afterwards, never proposed. The `profile-or-project` row covers taking an entry out of a project, and still counts only on autonomy or a triage key. This meets the acceptance criterion.
