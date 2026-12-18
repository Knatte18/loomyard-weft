```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: finding everything outside the diff's lines that its changes force, and anything it leaves wrong.

**Per change: what reads it, and whether it is covered**

1. **Relay skips the answerer for raddle senders** (`answerer.go` `offerAnswerer`, `answererMaySettle`)
   - Caller `mailbox.go:328` `forwardPost` sends an unanswered question to `dispatch`. Covered.
   - `relayengine/doc.go` documents the route. Covered.
   - `docs/overview.md:2750` and `:2764` cover it: the general "one answerer for each question" line now has its raddle exception in the same paragraph.
   - The test sits in `answerer_test.go` inside the existing broad test. Covered.
   - The answerer stencil's dropped raddle rule: nothing else pins it (checked `jobtexts_test.go`). Covered.
   - Parent directive rendered into the raddle seat (`parent-directive-operator-ban.md:4`, through `seatengine/prompt.go:113` with `Interactive` false in parent mode): **not covered**, see F1.
   - Raddle stencil asks (`raddle-template-agent.md:34`, `:141`): partly covered, see F1 and F2.

2. **`agentname.RoleRaddle`**, now the value of `loomengine.raddleRole`
   - `raddletable.go:150` `RolePrefix`. The numbered `raddle-N` form comes from `NumberRole` and is matched by `MatchesRole`. Covered.
   - `agentconfig.RoleRaddle` is a separate config-role type with the same value, which the diff leaves alone. Fine.
   - PATTERN-agent-addressing "Agent name" rule (parse and match only through `agentname`): followed.

3. **`raddle-propose` posts no notice in parent mode; `raddle-approve` needs none there**
   - The `notice_posted` output key has no reader outside the verb.
   - `NoticeSession` doc (`loomshed/raddlestate.go:27`) is still accurate.
   - The verb doc comments and help text for both verbs are updated.
   - Parent-mode `mode_rules` in `raddletable.go` are updated. Interactive `mode_rules` (`raddletable.go:82`, "tells your parent that a proposal waits") are still true.
   - `docs/overview.md:1530` is updated.
   - The old parent-mode notice text "waits for your approval" appears nowhere in `internal/`, `contracts/` or the other docs; only a `docs/research` file matched, and that line is about pull requests, not raddle. Covered.
   - Tests `raddleverbs_test.go:230`, `:311` are updated. Covered.

4. **Orch role trigger and `role-raddle-split.md`**
   - The `orchrole.go:42` embed is unchanged.
   - `orch-role.md:44` trigger is updated.
   - The forward instruction stencils (`autonomy-kind-question.md`, `autonomy-question-narrow.md`) agree with the file's last two lines.
   - Agreement with the raddle stencil's asks: see F1 and F2.

5. **Commit messages:** no `Pattern-Departure:` trailer. A `Root-Cause:` trailer is present on `e6006232` and names the defect, not a symptom. No declared PATTERN changes. PATTERN-run-relay: no second path to the orch is added; the parent-mode notice is removed. Covered.

**Findings**

**F1 — MEDIUM — consistency**
- **Where:** `internal/relayengine/answerer.go:209-211`, `contracts/orchrole/role-raddle-split.md:12`, `internal/relayengine/doc.go:40-41`, `docs/overview.md:2764-2765`
- **Summary:** each of these says a raddle agent asks its parent only for approval or a record change ("one of two asks"). But in parent mode the raddle seat gets the operator-ban line, so it may put any question to its parent. Such a question now skips the answerer, and the orch's role file tells it to read the question as one of two asks it may not be.
- **Evidence:** `contracts/stencils/parent/parent-directive-operator-ban.md:4` says "Put every question you would ask the operator to your parent this way". `internal/seatengine/prompt.go:113` renders `Directive(..., table.Interactive)`, and `raddletable.go:144` sets `Interactive` only in interactive mode.

**F2 — LOW — consistency**
- **Where:** `contracts/orchrole/role-raddle-split.md:16-17`
- **Summary:** the second ask is described only as a decision the board entry states and the record lacks. The raddle stencil also asks the parent to put in a board decision that changes the record, and to replace a record bullet that is cut short or superseded.
- **Evidence:** `raddle-template-agent.md:33-34` and `:140-141`.
- **Also:** the file says "put the decision into the record" but names no verb for doing it. The question forward's rules don't name one either (`autonomy-kind-question.md`); `autonomy-kind-run-post.md` names `lym loom decision add`, but that stencil does not apply to a question.

**Tool calls**
1. grep for `notice_posted`, waiting-notice and raddle-approval wording across `internal/`, `contracts/`, `docs/`: readers of the changed output and texts beyond the manifest.
2. grep for docs and stencils naming the answerer or raddle approval: other descriptions of the changed route.
3. Read of `docs/overview.md` answerer lines, `:2005-2014`, and the `orch-role.md` relay lines: whether the remaining descriptions are left wrong.
4. grep for raddle in `jobtexts_test.go`, `orchrole.go` and relay/orch tests: tests or embeds that pin the changed texts.

I created no throwaway repository.
