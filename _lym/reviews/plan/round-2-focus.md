---
round: 2
focus:
  - "Read `_lym/plan/23-area-slack-relay.md` and every card that edits `internal/areaengine`, `internal/slackengine` or `internal/hubgeom`: settle whether the planned imports among those packages form a cycle, and whether each in-area reader of Slack credentials, presence or relay state is routed through the `slack-relay` verb; search every caller of `slackengine.RequireConfigured`, `RelayLive`, `ReadPresence`, `WritePresence` and `ReadCredentials` outside the relay."
  - "Read `_lym/plan/22-area-slack-records.md` against `PATTERN-config-layers`: settle whether any card has a package other than `internal/configengine` open or stack a module's layer files, and whether every relay-side read of a hub file (forwarding, board, beam, pause, config) opens through `OpenBeneath`; search every `ReadForwarding`, `ForwardingOn` and `ForwardingPath` use in `internal/slackengine`."
  - "Read `_lym/plan/01-lymtemp-area-root.md` and the cards that point `TMPDIR` or `GOTMPDIR` at a run directory under the area root: settle whether each exported function they call exists in `internal/lymtemp` or is created by a card."
  - "Read `_lym/plan/17-host-refusal.md` and `_lym/plan/18-spawn-site-refusals.md`: settle which inputs reach each prescribed refusal, in particular a lym run from a pane whose cwd is under the area root, and a host daemon of a hub without an area delivering to an area hub whose daemon is down."
  - "Read each card that edits a function in `internal/proc`, `internal/areaengine` or `internal/lymtemp`: settle whether every signature, result and exported or unexported symbol the card names matches the code it names."
---

Focus targets the lenses that raised the gating findings of the prior round, as questions to settle against the code.
