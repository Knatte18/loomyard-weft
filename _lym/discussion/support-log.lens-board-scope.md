```yaml
lens: board-scope
outcome: reported
```

I reviewed the decision record's fit with the board (board-scope lens).

**Findings**

1. MEDIUM, class `decision`. Open risks / D2: creel's machine mail as a consumer. The parent's creel #8728 calls it a consumer of the network module "beside" the farm. The record keeps machine mail on the Slack relay and only lets a link carry named channels. So the parent's decision is only partly carried, and the writer left the gap open rather than settle it. Question for the parent: should this run move creel's machine mail onto peer links, or is the named-channel seam enough? Evidence: the parent's message in context, and the record's first Open risks line.

2. MEDIUM, class `decision`. D9 and Open risks against the entry's Part 2 rule. The entry says the root and administrator steps stay the operator's "but at most once per machine". D9 makes a package a hub adds after approval wait for a further root step: a logon task run on Windows, or the operator on Linux. That contradicts the entry's wording. The record names the risk but does not resolve it. Question for the parent: is a repeat root step for newly needed packages acceptable, or must packages also come without root? Evidence: entry body "at most once per machine", D9's Bound, and Open risks line 2.

3. LOW, class `scope`. D16 against `peer-watch-relea-followup-e1f1b8`. D16 adds a release channel to the operator's own `lym` through the peer service, and leaves the farm user's server to the follow-up task. No overlap of owned work, because the follow-up asks only for the farm user's server. Its body cites the `internal/farmserve` paths that D2 moves, which is a text-only overlap and no finding. The split looks right. I flag only that the follow-up's design premise ("a verified-release directory the farm user can read") will now rest on D16's peer service, and the record's Open risks line covers that.

4. LOW, class `consistency`. Title and Goal against the entry's title. The record retitles the task as the network module, which the parent's decision #8728 asks for. That is no contradiction, since the parent's decision wins.

**Goal points of the entry**
- Part 1, the farm code in its own module, testable without lym: met by D1–D5, widened to the network module per the parent.
- Its own `go.mod` in this repository, with the compiler holding the boundary: met by D1 and D3.
- A fast test suite on `farmkit` and a real sshd in a container, with no hub, run, board or tmux: met by D5 and D6. "Container" is read as a namespace container, which Auto-mode assumptions records.
- Kept in this repository, no split yet: met (Scope Out).
- Part 1 adds no behaviour: met in spirit. D14 and the others are Part 2.
- One start step: met by D11.
- Finds hub machines and offers itself, with one approval: met by D12 and D13.
- Keeps its own setup current after a `lym` change, with no script copied: met by D9 and D16, with the farm user's binary left to the follow-up.
- Comes back by itself after a reboot: met by D10, bounded by the sign-in on Windows.
- Serves the approved slots, with no second count: met by D14.
- Root steps at most once per machine: partly met; see finding 2.
- `AuthorizedKeysCommand` in place of the peer setup script's per-approval rewrite: met by D8.
- Joining through the orchs over creel, never the approval itself: met by D15. Serve-only machines are covered by D12.
- One pairing code shown on both machines, with one yes in a plain terminal on each: met by D13.
- Trust explicit, per hub; the approval shows the hubs; the peer model unchanged: met by D13 and Constraints.
- A link sends no code unless the hub turns the farm on and names the peer: met. D12 grants nothing, and `gate.farm.peers` is unchanged.
- Network (tailnet, outbound SSH, rendezvous or one fixed farm, the operator's choice): met by D12 and D17. Rendezvous is not built, and the entry presents it as one alternative.

**Entries, peers and parent commits checked**
- `peer-watch-relea-followup-e1f1b8`: no conflict; see finding 3.
- `peer-machines-live-trial`: no conflict. Its steps describe the old flow, and the record names that it needs a revision. That revision is a follow-up note, not this run's work.
- `peer-machines` (project): no conflict.
- `area-trial-sandboxes-round-3` (peer): no conflict, since it changes no files.
- `tender-sandbox-hub-reach` (peer): it touches `docs/overview.md`, a text-only overlap, so no conflict.
- `lym loom peers` lists no parent commits.

**Decision notes**
- No `Decision for farm-own-boundary:` note is on the board.
- The parent's decision came as creel mail #8728, not as a board note, and I read it in context.

**Tool calls**
- `lym board list`, filtered: checked for a `Decision for` note or new touching entries added since the writer's read. My context held only the earlier listing.
