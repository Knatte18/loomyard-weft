---
round: 2
focus:
  - "Card 2's sshd drop-in and peer key lines (_lym/plan/02-peer-setup-script.md): does every forwarding kind a peer key could use, TCP and unix-socket, stay bound to the forced command and the pinned ports? Settle it against sshd_config(5) and the farm server's handoff socket in internal/farmserve/handoff.go."
  - "Card 2's setup script steps that run as root inside the farm user's install directory: does each open, write or signal follow a path the farm user can plant, and does the Intent state the bound?"
  - "Card 4's TestFarmPair step (_lym/plan/04-start-word.md): does it start a farm server by any route other than lymbin.StartFarm, and does PATTERN.md's PATTERN-test-isolation entry still allow that as written? Any change to that entry has to be declared in the overview."
  - "Cards 7 and 8 (_lym/plan/07-pinned-forward.md, _lym/plan/08-live-peers.md): read each text and comment a card's change makes false, and each reader of the farm machine record, through the call chain. Settle it for peers that dial in by themselves."
  - "Cards 10 to 12 (relay, key line, own-user links): is every PATTERN background whose rule a card's change makes stale (cli-cobra, daemon-wakeups, lym-files) edited by some card, and does each card's Intent state what its new wait, lock or listener start can let through and what bounds it?"
---

The focus lists where to look in round 2 and puts no cap on severity.
