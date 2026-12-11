```yaml
lens: board-scope
outcome: reported
```

Lens: board-scope. I checked how the record fits the board and found two findings.

**Findings**

1. MEDIUM, class `decision`, on D2 and Open risks: `tenter-placeholders-state-probe` (T10) also claims `account_dir`, and only the parent can settle who builds it.
   - Evidence: T10's body, under "Fill every placeholder tenter's policy uses", lists `account_dir`: the session's Claude account config directory.
   - D2 builds the same placeholder, for session launches and for code runs.
   - The record names the overlap under Open risks but builds it anyway. The two entries would then fill one placeholder in the same `tenting.ForAgent` path from two runs.
   - Question for the parent: does this run own `account_dir`, with T10's body dropping it, or does D2 wait for T10?

2. LOW, class `consistency`, on D6: the entry asks for the alert to reach the orch "over creel", but D6 uses the dobby's notice seam, whose transport the record never confirms.
   - Evidence: the entry says the dobby "sends a budget alert to the hub's orch over creel and to Slack". D6 sends through "the notice its tenter policy watch uses".
   - The exploration said that seam's transport was not traced; other dobby notices use creel topics.
   - Fix: state that the notice reaches the orch as creel mail, or name the creel path D6 uses.

**Goal points of the entry**

- A starting `_tenter/` network section in lym's docs, with the env keep list, trusted Anthropic and GitHub hosts for the hub's repositories, and registries as budgeted public hosts: met by D1.
- Gate tiers covered by the same section: met (D1 setup steps).
- `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, so no telemetry hosts: met by D3.
- Credentials for trusted hosts stay outside the tent, origins move from ssh to HTTPS, Claude goes through `ANTHROPIC_BASE_URL`: met by D1, D4 and D5.
- An account placeholder naming the account's credentials file and token field, with the route refusing other tokens: met by D1 and D2, but contested with T10 (finding 1).
- Settling how Claude Code's token refresh writes the credentials file from outside the tent: left to `tented-token-expiry-restart`, which the board filed for exactly that. No finding.
- A GitHub route that strips the program's credentials, injects the hub's token and allows pushes only to the hub's repositories: met by D1's `github` route.
- The dobby's budget alert to the orch and to Slack: met by D6, with a transport question (finding 2).
- Closing the Slack relay, creel to a less confined hub, and `lym selfreport`: met by D7, D8 and D9.
- The wait on tenter's tag of netconfine: the record reads it as met by `v0.2.0`. The board released the task on 2026-12-11, which agrees. No finding.

**Entries, peers and commits checked**

- `tenter-placeholders-state-probe`: conflict, finding 1.
- `tented-token-expiry-restart`: none. The record defers token renewal to it.
- `tmux-verbs-outside-tent` (Sketch): none. D7 and D8 add checks in creel's daemon beside its strand broker and claim none of its request set.
- `area-trial-lyt`: none. It depends on this task, and the record leaves budget tuning to it.
- `deploy-needs-operator-approval`: none.
- `tenter-config-di-followup-9cd3e7`: none on the board. D4 moving the area token files touches closed-area code; that belongs to the existing-paths lens, not this one.
- `closed-area` (project): none. D10 files its note there, as a note.
- Peer `tenter-in-lym-binary` (Darn-Write): none. Its record is the entry body only. Once it lands, the record's tenter-version constraint applies to the built-in tenter instead of the PATH binary.
- Peers `circling-decision-torn-wedge`, `parentlock-zombie-holder`, `tender-resume-hold-unlocked`, `board-note-slug-path-escape`, `anchor-resume-drops-edits`: none. No changed path touches tenting, creel, githubclient, the dobby or selfreport.
- Parent commits: `lym loom peers` lists none.

**Decision notes**

- No `Decision for area-network-policy:` note is on the board, and none was unreachable.

**Tool calls**

1. `lym loom peers`: the peer list and parent commits were not in my context.
2. `ls` of the `tenter-in-lym-binary` worktrees: to find the nearest peer's record, whose path my context lacked.
3. Read of `tenter-in-lym-binary-weft/_lym/discussion/decision-record.md`: that peer's record was not in my context.
