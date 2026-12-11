---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:65
    summary: The github and github-api routes publish in bulk, unbudgeted, to the hub's own repository, which is public, and D1's Bound does not state it; this breaks the Goal.
    fix: "In D1, drop `POST .../git-receive-pack` from the `github` route, since D1's own setup step pushes through lym's unconfined pusher; keep it only for a tented lym path the Decision names. For the `github-api` route, allow only reads by default. Allow the pull-request and comment writes only for a tented path the Decision names; if one does, rewrite D1's Bound to say that each allowed write publishes its body, unbudgeted, to whoever can read the repository, and that the hub's repository (`Knatte18/loomyard`) is public. Add a matching line to D9's Bound, since \"no issue creation\" does not close comments or PR bodies. Unverified: which tented lym verb, if any, pushes or comments today."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:62
    summary: "The anthropic route's deny_body misses URL-sourced image and document blocks; Anthropic's servers fetch a URL the program chooses, which carries data unbudgeted, the same class D1 refuses web_fetch for."
    fix: "Add to D1's `anthropic` `deny_body` a selector refusing a content block whose `source.type` is `url`. Pin both facts the Decision rests on as a Constraint: that the Messages API accepts URL sources for image and document blocks (Anthropic's Messages API docs, cited by page), and that tenter's body-selector grammar can reach `messages[].content[].source.type` (tenter's proxy package, route.go, `guardBody`). Unverified in this review: neither the docs page nor the selector grammar's nested-array support was read. If the grammar cannot reach the field, state the URL-source channel in D1's Bound and under Open risks."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:130
    summary: D4 moves githubclient's credential directory, which also holds the Slack presence, peers and socket-lock files that a tented orch's turn hooks read and write; and lym versions on one machine then take two different socket locks.
    fix: "Rewrite D4 so that only the GitHub token cache and `slack.json` move to the new directory, and the Slack presence, peers and socket-lock files stay where `hubgeom.SlackMachine` puts them today, which a tent may read. Say this in D4 and name the tented hooks (`internal/slackcli/hook.go`) that need those files. Then the socket lock stays one per machine across lym versions. If those files move too, D4 names how a tented hook reaches presence and how old and new binaries share one socket lock."
  - id: F4
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:195
    summary: "D7's uncounted program posts and D8's program-mail exemption go by the sender's claim, which creel accepts from an orch pane and from a process in no pane (`resolveSender`), so a tented orch or tented code run can sign as a program and skip both."
    fix: "In D7 and D8, judge a program sender as tented when its peer process is tented, the same test D8 uses for strands: its network namespace or its pane's tented launch. Its posts are then counted (D7) and refused to untented receivers (D8). Exempt only a program sender whose peer is outside every tent. Add that case to the D7 and D8 acceptance tests, named as guarding the Goal."
  - id: F5
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:113
    summary: "D2 reads a code run's account from the inherited `CLAUDE_CONFIG_DIR`. D1's `env.keep` drops that variable at a nested tenter start, and a tented agent sets it to any directory. So the llm-tier Claude's token mismatches the `account_dir` pin, or the agent pins the route to a foreign account."
    fix: "In D2, a code run started from a session passes the account named in lym's own record of that session, never the inherited variable, and refuses a directory that is not in lym's account registry. In D2 or D3, a tented code run gets `CLAUDE_CONFIG_DIR` set inside tenter to the `account_dir` it passes, through the wrap site's env list, as `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` is set. Extend D2's acceptance test with a numbered-account code run whose inner environment carries that directory. Unverified: whether a code run started by a tented verb can read the session's run record from outside the tent."
  - id: F6
    severity: BLOCKING
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:150
    summary: "D4 leaves the closed area's `area-token-*` GitHub token files in the per-user config directory, which D4's own rationale says every tent must read. That contradicts the declared PATTERN-tent-exits text, \"no lym credential readable in a tent\"."
    fix: "Either bring the area token files into D4's launch check and state where `areaengine` places them outside every tent's read grant, or change the declared PATTERN-tent-exits text and D4's Bound to name the area token files as the one lym credential a tent in a closed area may read, and why. Unverified: the area token files' exact directory; the support log's turn 3 says the machine's directory holds them."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:215
    summary: "D8's receiver rule rests on a per-worktree switch, but `shuttle.tenting` is CategoryConfinement and set only in the hub's default layer. Its last-launch record (`RunState.Tented`) is never written by `RevivalWrap` revivals and does not cover the orch. So the way forward cannot be done, and a revived untented receiver reads as tented."
    fix: "Rewrite D8's receiver rule to judge by the receiver's last launch alone. Have the revival path (`RevivalWrap` in `internal/shuttleengine/tenter.go`) write `Tented` for the session it starts, and name the record an orch receiver is judged by (orchengine's restart record). Change the way forward to relaunching the receiver under tenter. Correct Q8, Q14 and the matching rejected alternative in the support log to the same premise."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:108
    summary: "D2's list of starts omits the reed, batten and area revivals through `RevivalWrap`, which call `tenting.ForAgent` with no account. So a tented session's resume refuses under a policy that declares `account_dir`."
    fix: "Add the revival path to D2's list, naming the account it passes, read from the revived run's record. Add a revival row to D2's acceptance test."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:212
    summary: "D8 judges a sender by its network namespace read from the peer pid, with no pinned result for reading `/proc/<pid>/ns/net` of a process in tenter's child user namespace. It does not say what happens when that read, the peer, or the receiver's last-launch record cannot be read."
    fix: "Pin the namespace read as a Constraint, with the observed result of the daemon reading a tented process's `/proc/<pid>/ns/net` under tenter v0.2.0 (tenter `cli/namespace_linux.go`, `CLONE_NEWNET`) and the command that showed it. State in D8 that a sender or receiver whose tenting cannot be read counts as tented for the sender and untented for the receiver, so the post is refused."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:136
    summary: "When an older lym rewrites the token cache at the old place after it has already moved, migration leaves both files, and the refusal's way forward (deploy the current lym) never clears the stale old-place file."
    fix: "In D4, have migration replace the new-place file with a newer old-place file, or remove the old-place file when the new place already holds one, under the same lock. Or make the refusal's way forward name removing the old-place file by its path. Add that case to D4's githubclient test."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:166
    summary: "D5's Bound says an unmarked tented process reaches GitHub only as an untrusted host. In fact any tented process can call the github and github-api routes on 127.0.0.1 directly and get the operator's token injected, whatever the mark."
    fix: "Rewrite D5's Bound: every tented process, marked or not, reaches what the `github` and `github-api` routes allow under the operator's token, since tenter's proxy injects it on the program's loopback; the mark only decides where githubclient sends its calls. With F1 applied, that reach is reads plus the writes D1 names."
  - id: F12
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:227
    summary: "D8's Bound says creel is the one channel it closes and names board and Bolt files as what remains. It omits mail that lym programs relay from a tented orch's verbs, such as `lym loom decision add` mailing the run's agent from `<shortname>:LOOM`, which the agent obeys as its parent's word."
    fix: "Extend D8's Bound to name program-relayed mail that carries a tented strand's text, such as LOOM's decision mail, as a remaining instruction channel. Alternatively, have D8 refuse such a relay when the verb's caller is tented and the receiving run is untented."
  - id: F13
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:223
    summary: "D8's receiver rule judges a receiver by its worktree and session launch, which a program receiver such as `<shortname>:SLACK` has neither of, while D7 expects tented posts to that program to go through. The record does not say how D8 judges a program receiver."
    fix: "State in D8 that a post to one of the hub's own programs is outside the receiver rule, and that D7 bounds the posts to `<shortname>:SLACK`. Add a tented-to-program row to D8's acceptance test."
  - id: F14
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:301
    summary: The acceptance criteria for D4's githubclient test, D5, D6, D7, D8 and D9 name no tier. The PATTERN-tent-exits background file, which the change must make true, appears only under Notes.
    fix: "Name the lowest tier that holds each of those tests in its bullet, as the D1 and D4 launch-check bullets do. Add a `Review:` bullet that `pattern/PATTERN-tent-exits.md` (new) states the entry's rules and names the tests that hold them."
  - id: F15
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/support-log.md:106
    summary: The rejected alternative that rejects judging a tented sender by its network namespace contradicts D8 and Q13, which judge the sender that way.
    fix: "Remove that bullet from the support log's Rejected alternatives, or reword it to reject judging the receiver by its network namespace, if that is what was rejected."
  - id: F16
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:176
    summary: "D6's alert line carries the event's `host`, a name the tented program chose, to the orch and Slack as a program post outside D7's budget."
    fix: "State in D6's Rationale or a Bound that the host name is program-chosen text, bounded to one line per budget and host a day, or cap the host field's length in the line."
---

### [BLOCKING] Public repository makes the GitHub routes a bulk publication channel

**Location:** `_lym/discussion/decision-record.md:65`, D1 and D1's Bound at line 94.

**Issue:** `gh repo view Knatte18/loomyard` reports the hub's repository as PUBLIC.
The `github` route allows `git-receive-pack`.
The `github-api` route allows pull-request and comment calls.
Trusted routes have no budget (tenter README, Trusted routes).
So a tented program can push any local bytes to a new branch, or post them as PR bodies or comments, and they publish at once.
D1's setup step already puts pushing on lym's unconfined pusher, so the tent may need no write at all.

### [BLOCKING] URL-sourced content blocks get past the anthropic route's deny_body

**Location:** `_lym/discussion/decision-record.md:62`

**Issue:** D1 refuses server-side `web_fetch` because it "sends to a URL of the program's choosing unbudgeted".
An image or document block with a URL source makes Anthropic fetch a URL of the program's choosing too, and it is not denied.

### [BLOCKING] D4's directory move takes the Slack presence, peers and socket lock with it

**Location:** `_lym/discussion/decision-record.md:130`

**Issue:** `hubgeom.SlackMachine` (`internal/hubgeom/slackgeom.go`) places the token, socket lock, presence and peers files in `githubclient.CredentialDir()`.
The tented orch's prompt and reply hooks read and write presence.
After the move, either the tent is granted the directory and the check refuses it for `slack.json`, or the hooks fail.
Only two files migrate, so older binaries keep the socket lock at the old place.

### [BLOCKING] Program claims bypass D7's budget and D8's refusal

**Location:** `_lym/discussion/decision-record.md:195`, with D8 at line 223.

**Issue:** `resolveSender` (`internal/creelengine/identity.go`) returns a `ProgramSender` for a program claim from an orch pane, and from a process in no pane.
The claim is a field the client sends over the socket.
A tented orch, or a tented code run outside any pane, can sign as a program, post to `<shortname>:SLACK` uncounted, and mail an untented strand.

### [BLOCKING] D2's code-run account comes from a variable the tent drops and the agent controls

**Location:** `_lym/discussion/decision-record.md:113`

**Issue:** `env.keep` lacks `CLAUDE_CONFIG_DIR`.
`gatecli`'s `confinedEnv` does not re-set it, so the llm-tier Claude in a nested tent runs on `~/.claude` while `account_dir` pins the numbered account.
A tented agent can also set the variable to a directory it writes, which pins the `anthropic` route to a foreign account: the bulk channel tenter's README warns of.

### [BLOCKING] Area token files stay readable, against the declared PATTERN-tent-exits

**Location:** `_lym/discussion/decision-record.md:150`

**Issue:** The declared PATTERN text reads "no lym credential readable in a tent".
D4 keeps the `area-token-*` files out of its move and check.
D4's rationale says a policy must grant the per-user config directory for reading, and the support log says that directory holds them.
A violation of a declared PATTERN entry is BLOCKING under the round's rules.

### [MEDIUM] D8's receiver rule rests on a hub-level switch and a record revivals skip

**Location:** `_lym/discussion/decision-record.md:215`

**Issue:** `CategoryConfinement` (`internal/configengine/layers.go`): "Only the hub's default layer sets it".
`RunState.Tented` is written only by Runner launches, never by `revivalLine`, which can start a session without tenter.

### [MEDIUM] D2 omits revivals

**Location:** `_lym/discussion/decision-record.md:108`

**Issue:** `revivalLine` calls `tenting.ForAgent(tenterPath, boltDir, worktreeRoot)` with no account.
Under a policy that declares `account_dir`, tenter refuses the resume.

### [MEDIUM] D8's namespace judgement is unpinned and silent on failure

**Location:** `_lym/discussion/decision-record.md:212`

**Issue:** tenter v0.2.0 clones `CLONE_NEWNET` (`cli/namespace_linux.go`), but no observed read of the peer's namespace is recorded.
D8 does not say which way an unreadable sender, a reaped peer or a missing launch record falls.

### [MEDIUM] D4's refusal cannot be cleared when a file sits at both places

**Location:** `_lym/discussion/decision-record.md:136`

**Issue:** Migration keeps an existing new-place file.
An older lym's refresh, which runs within the 12-hour `cacheFreshness`, rewrites the old place.
The way forward, deploying lym, removes nothing.

### [MEDIUM] D5's Bound misstates what an unmarked tented process reaches

**Location:** `_lym/discussion/decision-record.md:166`

**Issue:** The trusted routes listen on the program's loopback and inject the credential for any caller.
The mark only steers githubclient.

### [MEDIUM] D8's Bound omits program-relayed mail

**Location:** `_lym/discussion/decision-record.md:227`

**Issue:** LOOM's decision mail carries a tented orch's text to a run's agent, and the agent obeys it as its parent's word.
D8 exempts program mail.

### [MEDIUM] D8 does not say how a program receiver is judged

**Location:** `_lym/discussion/decision-record.md:223`

**Issue:** Read literally, the receiver rule judges `<shortname>:SLACK` untented and refuses the tented orch's Slack replies, which D7 means to budget.

### [MEDIUM] Acceptance criteria leave tiers and a doc statement to infer

**Location:** `_lym/discussion/decision-record.md:301`

**Issue:** The rubric requires each test's intent and tier, and each doc statement the change makes true.
Several test bullets name no tier, and the PATTERN background file is only a note.

### [LOW] Support log rejects what D8 picked

**Location:** `_lym/discussion/support-log.md:106`

**Issue:** The support log rejects judging the sender by its network namespace, but Q13 and D8 picked exactly that.

### [LOW] D6 relays a program-chosen host name

**Location:** `_lym/discussion/decision-record.md:176`

**Issue:** The `host` field is chosen by the tented program and reaches Slack outside D7's count.
It is a small channel.

## Rejected

- Existing-paths' note that `fabriccli/openprheads.go` and `prreview/head.go` are missing from D1's allow-list sources: call-site enumeration is excluded by the rubric, and the fork itself raised no finding.
- The Open risk on `account_dir` overlapping `tenter-placeholders-state-probe` (focus 8): it concerns another entry's scope, which only the parent or operator changes, so the record rightly leaves it to the parent. No finding.

## Focus departures

- "Check the repositories' visibility assumption and the deny_body list against the Anthropic API docs." I checked visibility with `gh repo view`. I did not fetch the Anthropic API docs; F2's fix names the pin as unverified instead.
- "D6's alerting: settle whether a tented program can write, truncate or forge the events file, and how the orch and Slack destinations behave with their own offsets when the button is off, no orch is running, the file rotates or the dobby is down." Forging is settled as held: tenter refuses a write grant over the events file. Button-off, no-orch, rotation and dobby-down behaviour were not traced past D6's own offset rules, which per-destination offsets and the short-file rule cover on their face.
