```yaml
lens: board-scope
outcome: reported
```

Lens: board-scope. I checked the record's fit with entry `farm-two-machine-builds`, the entries that touch it, and the peers that `lym loom peers` lists.

**Goal points of the entry**
- Every linked machine runs the same `lym` version, one build. Met by D1, D4, D5 and D6.
- Neve's deploy also deploys to every linked machine: `lym`, `lymfarm` and plugins, over the links the farm holds or opens. Met by D1, D4, D6 and D7. Delivery rides the farm's farmwire connections. For OSL46 those run inside the SSH reverse forward its listener opened. For a direct-transport hub they are plain TCP, which still counts as "links the farm already holds". The farm machine's own user gets only `lymfarm`. The entry's phrase "as `lymfarm` reaches the farm today" supports that.
- A machine on another build takes no work from, and sends none to, a machine on the deployed build until it updates. Met by D5.
- OSL46 holds an SSH link it opened itself, and the build reaches it over that link. Met, with a bound: the link exists only while OSL46's listener runs, and D7 states that bound (see the LOW finding below).
- A machine that is not linked goes on as today. Met by Scope Out and D3.
- Open: what an install replaces, and how it keeps config and plugin state. Met by D6.
- Open: what a receiver checks so only a build from an approved machine runs. Met by D3 and D6.

**Entries, peers and parent commits checked**
- `lym-peer-mesh` (F4, note): no conflict. The note names this task as the deployer of one version. Its future single `lym` farm binary and its peer approvals are out of scope here (Scope Out).
- `gate-runs-view` (T11): depends on this task. No conflict.
- `machine-setup-helper` (T8, peer, record read): no conflict. Its Scope Out excludes "Building or installing lym itself", so lym's distribution stays with this task.
- `hub-view-farm-state` (E2): no conflict.
- Peers `tent-git-grants-drop` and `tent-prime-claude-settings-read`: no conflict. D3 relies on the credential directory staying unreadable to tents, and neither peer changes that.
- Peers `fabric-pull-spins-after-rev-list` and `burler-git-tag-list-mutating`: no conflict.
- Parent commits: `lym loom peers` lists none.

**Decision notes**: the board shows no `Decision for farm-two-machine-builds:` note, and the record has no `Added after Discussion` entries.

**Findings**
- LOW, decision class, D5: Should Neve's dev builds lose farm runs? D5's bound sends a Neve hub on a `deploy-dev` build to local gates while the farm runs the deployed release. The entry says Neve is the one machine that develops `lym` but does not settle this case. It follows from the entry's "another build takes no work" rule, so it is consistent. The parent may still want to confirm it, since dev work on Neve loses the farm.
- LOW, D3 against `lym-peer-mesh`: the record adds a release-key pin separate from the existing Slack `lym approve` machine approvals. `lym-peer-mesh` foresees machines approving each other. That is no conflict today, but the mesh may later want one approval record instead of two. Evidence: D3, and the `lym-peer-mesh` body's "Two machines work together only after each has approved the other".
- LOW, D7 against the entry's "holds an SSH link it opened itself": the record does not keep OSL46's link held. It exists only while a gate call's listener lives, so an idle OSL46 updates at its next gate call. The entry's wording suggests a held link. This is a softer reading of the entry, and D7 states it as a bound.

**Tool calls**
- Read `machine-setup-helper`'s decision record (Goal through D3). My context had only its board entry, and I needed its scope to check for overlap on installing `lym`.
