---
round: 2
focus:
  - "Card 7 adds `-test-policy` and `-test-policy-recheck` to the farm serve and probe modes in cmd/lym/farm.go. Read what the Intent says those flags skip and what bounds them. The farm user's authorized_keys line in internal/gatecli/farmssh.go has no forced command, and the sender writes the server's argv."
  - "Check that a policy that approves farmkit.Peer for farmkit.Origin also admits the pairings that gatecli's tier1 farm tests send once card 9 lands. Read how internal/gatecli builds the pairing's peer and origin, and what internal/hubforge gives as the hub's origin. Also check whether card 7's checkServable refusal of an empty Peer or Origin can pass its own batch gate before card 9 sends them."
  - "Card 7 nests the tree and build stores as <peer>/<hub>. Read every walk and test that reads the store layout in internal/farmserve and internal/gatecli, including the trim and listing code. Check that each card that changes the layout names them."
  - "Read the queue report that card 7 builds against internal/gateslot/chooser.go, which subtracts Holders and Queued from Slots. Does a peer with a free cap read the farm as full while another peer holds slots? Does the report name another peer's worktrees?"
  - "Read Revoke and SetServing in card 1 and the CLI verbs in card 3. Can each branch they prescribe be reached from an input, and can a machine that only sends runs be told to run a setup script?"
  - "Read scheduler.measure and grantHeads in internal/farmserve/scheduler.go against card 7's cap rule. When the head request is skipped and a later one is granted, does measure take its reading for the same request?"
  - "Check whether the farm start script and its log in internal/gatecli/farmssh.go stay named by hub alone while the overview keys pairings by <peer>/<hub>. Also check whether lym gate farm start reaches the peer cause for a hub that sets only gate.farm.peers, before the empty Farm.SSH refusal."
---

Round 2 re-reads the areas the round-1 findings touched, since the fixes to them are new text no fresh reviewer has seen. Beyond these, review the plan under the full rubric.
