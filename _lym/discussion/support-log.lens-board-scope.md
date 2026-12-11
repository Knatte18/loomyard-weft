```yaml
lens: board-scope
outcome: reported
```

Lens: board-scope. I checked the decision record and support log against the board, the peer runs and the touching entries.

**Findings**

1. **MEDIUM** (scope, D1 and Open risks): D1 relies on placeholders that only `tenter-placeholders-state-probe` (T10) fills, yet this task has no `depends_on` on T10.
   - D1 says creel's socket is "the one socket every tented session must already reach to post mail, so the broker needs no new grant in any hub's policy".
   - T10's body says lym fills only `worktree`, `bolt`, `git_common_dir` and `bolt_git_common_dir` today. T10 is the entry that adds `lym_temp` (`lymtemp.Dir()`, under which creel's socket lives) and `creel_dir`.
   - Until T10 lands, a hub policy cannot name creel's socket directory through a placeholder. Whether tented sessions reach creel today depends on each hub's own `_tenter/` policy, not on anything lym guarantees.
   - The board shows T10 waiting on T8 and others, with no edge to this task.
   - Fix: either state in Open risks that D1's "no new grant" holds only where a hub's policy already grants creel's socket root, naming T10 as the entry that makes this expressible, or make the claim conditional in D1. This does not edit any board entry.

2. **LOW** (consistency, Scope's Out list): The Out list names T10 for "the placeholders and per-user state probe", but D7 extends the same tenter check start in `internal/shuttleengine/tenter.go` that T10's probe change also extends.
   - The overlap is text only and there is no design conflict: T10 checks write access to lym's per-user state, and D7 checks connect access to reed's socket.
   - It is no contradiction. I note it only so the parent sees that two queued changes touch the same check.

**The entry's goal points**

| Goal point | Met? | Where |
|---|---|---|
| A tented session gets no tmux socket | Met | D7. Held by a launch check, consistent with the closed-area rule that lym writes no policy. |
| Each verb that needs reed's tmux server asks a lym daemon outside the tent | Met | D1, D6 |
| The entry's named verbs are covered: `await-forks`, `shuttle run`, `agent`, `open`, loom's agent steps, burler, webster, and the gate fixer in `detachfixer.go` | Met | Scope In |
| A narrow request set such as start, list and wait on forks | Met | D3. Wait is covered client-side over files and `list`; the entry's "such as" does not require a wait request. |
| Each request is checked against the asking session's run and role | Met | D2, D4 |
| The daemon never types arbitrary text into a pane | Met | D3 |
| The Discussion settles which daemon, the request set and how a request names its caller | Met | D1, D3, D2 |

**Entries, peers and parent commits checked**

| Item | Conflict? | Note |
|---|---|---|
| closed-area project body | None | Creel's daemon runs outside tenter, and the record writes no policy. |
| `reed-replay-rewr-followup-f23a98` (peer at Finalize, record read) | None | It moves launch scripts under per-user state, and D3's relaunch replays through `RevivalWrap`. |
| `tenter-config-di-followup-606710` (peer at Finalize, record grepped) | None | It catches a `_tenter/` change at the Bolt pull, which is separate from D7. |
| `tenter-placeholders-state-probe` (T10) | Finding 1 | Also overlaps D7's file, see finding 2. |
| `tenter-in-lym-binary` (T8) | None | |
| `tented-token-expiry-restart` (T11) | None | |
| `pattern-lym-files-confined-state` (T4) | None | |
| `tent-policy-prob-followup-5959d9` (T7) | None | |
| `bug-hunt-sessions` (T14, Ready) | None | Research only. |
| `area-network-policy` (E1) | None | |
| `area-trial-lyt` (R2) | None | Parked. |
| Other peers (`review-spend-after-cuts`, `trial-writer-cannot-wire-hub`, `bug-hunt-fabric`, `bug-hunt-runs`) | None | No overlap. |
| Parent commits from `lym loom peers` | None | The list was empty. |

**Decision notes:** No `Decision for tmux-verbs-outside-tent:` note appears on the board, and the record has no `Added after Discussion` entries. There was nothing I could not reach.

**Tool calls**

1. Listed the hub directory, then grepped the `reed-replay-rewr-followup-f23a98` record. My context held only that peer's board body and changed paths, not its decision record.
2. Read the head of that record and grepped `tenter-config-di-followup-606710`'s record for probe and socket text. My context had neither record's decisions.
