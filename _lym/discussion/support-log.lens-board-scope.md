```yaml
lens: board-scope
outcome: reported
```

Task: board-scope lens review of the machine-setup-helper decision record and support log.

The record fits the board. I found no BLOCKING or MEDIUM findings and no `decision`-class finding for the parent.

**Findings**

- **LOW — Open risks, D4 (consistency).** The record's first open risk says "whichever lands second" adds the Rust row's `machine` block. `lang-rust-row` is already at Code-Bouncer, while this task is still at Discussion, so it will almost certainly land before this run's Plan.
  - Fix: state plainly that the plan adds a `machine` block to the Rust row (cargo and rustfmt through rustup, cargo-nextest by its own installer) and keep the conditional only as a fallback.
  - This is not a conflict: the Rust entry rules the farm out and says nothing about a machine install list.

**Goal points of the entry**

- Find what a new machine lacks for lym and its hubs: met by D1, D5 and D6.
- Help install it, not only report it (operator, 2026-12-14): met by D1, D2 and D3. The check-only verb is rejected.
- A hub's own machine gets the help the farm script gives a farm machine: met. Farm machines stay out of scope, so the record does not duplicate `internal/gatecli/farmssh.go`.

**Entries, peers and parent commits checked**

- `lang-rust-row` (peer, Code-Bouncer): no conflict.
  - Its entry rules out the farm, a rustup toolchain kind and cargo-lock. The record adds no farm kind; its rustup line is an installer in the machine block, not a farm toolchain kind.
  - Both edit `languages.yaml`, the survey and `docs/research/README.md`, which is only a text overlap. The ordering note is the LOW finding above.
- `lym-peer-mesh` (note): no conflict. It concerns farms and deploying lym across machines; the record builds and deploys no lym.
- `farm-two-machine-builds`: not read. The board list puts it under farm and gate builds, which this record leaves out of scope. No conflict is likely.
- `tent-git-grants-drop`, `fabric-pull-spins-after-rev-list`: peers with empty changed paths, unrelated. No conflict.
- `tenting-na-without-landlock` (note): no conflict. The record only reports Landlock through tenter's own check when a hub tents; it does not decide tenting behaviour.
- Parent commits: `lym loom peers` lists none.
- Hub-wide config: no decision writes any config. The task's own entry is not edited and no task is filed.

**Decision notes**

- The board list in context shows no `Decision for machine-setup-helper:` note, so there was none to read.
- The record has no `Added after Discussion` entries.

**Tool calls**

- `lym board get` for `lang-rust-row` and `lym-peer-mesh`, in one call. My context held only their list lines, not the entry bodies needed to check scope conflicts.
