---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-agent-addressing.md#Tented to untented
    summary: The section's Rule line still says creel carries no tented-to-untented mail in one hub, contradicting the edited bullet and both PATTERN.md entries
    fix: "In pattern/PATTERN-agent-addressing.md, section `## Tented to untented`, change the Rule line's first clause from \"creel carries none, as a post, a reply, an inject or a forward, in one hub, across hubs or across machines;\" so it states the exception, for example \"creel carries none, as a post, a reply, an inject or a forward, in one hub, across hubs or across machines, bar a post, reply or forward to an orch of the sender's own hub;\". Leave the bullets and the Held by list as they are."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/creelengine/verbs.go:1060
    summary: The Goal asks creel to carry a tented sender's mail to its hub's orch, and the repository counts an inject as mail, but the diff exempts post, reply and forward only; the narrowing is the writer's own call, with no ruling
    fix: Leave the code in place and defer the finding to the run's parent, who rules whether an inject into the own hub's orch belongs to the exception the Goal asks for, or accepts the narrowing the change description states. The fixer changes nothing for this finding.
  - id: F3
    severity: LOW
    class: design
    origin: handler
    location: internal/creelengine/verbs.go:1060
    summary: A tented sender's inject into its own hub's untented orch is refused with a way forward that relaunches the orch under tenter, which a launch in the prime refuses; the followable way forward is to post the text as mail
    fix: "In `inject` in internal/creelengine/verbs.go, when the tented-receiver refusal hits an orch of this hub (the same test `refuseTentedMail` in internal/creelengine/tenting.go applies: parsed shortname equals s.geom.Shortname and isOrchName), return a refusal whose way forward names posting the text as mail, `lym creel post <orch> \"<text>\"`, instead of `relaunchWayForward`; keep the refusal's first part (sender runs inside a tent, receiver does not, nothing was posted). Update the row GuardsTheGoal_ATentedOrchsInjectIntoItsHubsUntentedOrchIsRefused in internal/creelengine/tenting_test.go, whose shared check at line 191 asserts the relaunch text, to assert the new way forward, for example by a per-row expected refusal substring. Unverified: that the changed row still fails once the inject refusal is removed. Moot if the parent's ruling on F2 lets the inject through."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: PATTERN.md:67
    summary: Commit 55ed85484 shortened the PATTERN-tent-exits entry's Slack clause from creel's daily budget to creel's budget, dropping the per-day bound the background's Rule states
    fix: "In PATTERN.md, entry `PATTERN-tent-exits`, restore \"daily\" in \"Slack within creel's budget\" (making it \"Slack within creel's daily budget\"), and if the rule text cap needs it, shorten another clause of the same entry without changing its meaning."
---

### [MEDIUM] The tented-to-untented Rule line states no exception

**Location:** `pattern/PATTERN-agent-addressing.md`, `## Tented to untented`, Rule line.

**Issue:** The Rule reads that creel carries no tented-to-untented mail, as a post, a reply, an inject or a forward, in one hub.
The diff adds the exception only to the In-one-hub bullet below it and to the two `PATTERN.md` index entries, so the section's own Rule contradicts its bullet and its index line.

### [MEDIUM] Inject into the own hub's orch left out of the exception without a ruling

**Location:** `internal/creelengine/verbs.go:1060`, `inject`, which still calls `refuseTentedReceiver`.

**Issue:** The board entry lists the refused mail as a post, reply, inject or forward, and its Idea asks creel to carry a tented sender's mail to its hub's orch, with no exception for inject.
The diff exempts post, reply and forward only and pins the inject refusal with a new row.
The narrowing rests on the change description's Design decisions alone; the record's Rulings section is empty.
Refusing the inject may be the safer reading, since an inject types sender text straight into the unconfined session's turn, so this is the parent's call.

### [LOW] Inject refusal into the own hub's orch names an unfollowable way forward

**Location:** `internal/creelengine/verbs.go:1060`; the way forward comes from `RelaunchWayForward` in `internal/creelcli/tenting.go:176`.

**Issue:** The refusal tells the sender to turn `shuttle.tenting` on and relaunch the orch under tenter.
The board entry records that a tented launch or revival in the prime is refused, so the orch cannot be relaunched that way.
The text a tented sender can follow is posting the same text as mail, which this change now carries; the new test row pins the relaunch wording instead.

### [LOW] PATTERN-tent-exits entry lost its daily bound

**Location:** `PATTERN.md:67`.

**Issue:** The base entry read Slack within creel's daily budget; commit 55ed85484 cut it to creel's budget to fit the rule text cap.
The background's Rule and `creel.tented_slack_daily_bytes` make the budget per hub and UTC day, so the index entry no longer states the limit.
The rest of the rewording in both entries (sender-confirmed, via Slack relay, tokens, bar an older lym's mid-session write) keeps its meaning.

## Rejected

- code-correctness finding 1, `post --interrupt` from a tented privileged sender now stops the orch's turn: the standalone `Interrupt` verb (`internal/creelengine/verbs.go:1130`) already lets the same privileged sender stop any strand's turn with no tented check, and `post --interrupt` hands the text over as mail rather than typing it into the turn, so the change opens nothing the rule keeps closed.
