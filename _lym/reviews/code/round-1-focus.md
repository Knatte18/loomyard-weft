---
round: 1
focus:
  - "D3 proof and encryption (lymnet/farmwire/peerproof.go, conn.go, lymnet/peerservice/exchange.go, link.go): do the signatures cover every field D3 names, is every frame after the two proofs encrypted and authenticated with keys of that exchange, and is nothing acted on before a proof that D3 or D4 does not allow?"
  - "D3 learning rules (lymnet/peerengine/learn.go, record.go, lymnet/peerservice/discovery.go, meeting.go): settle each bullet against the code, including who counts as a node to learn from, when a key counts as recorded, what drops with a replaced key, renames, a second name from one node id, and the 64-peer cap."
  - "D4 port proxy and WSL feed (lymnet/peerservice, lymnet/peerengine/windowssetup.go, lymnet/tailnet/feed.go): what does a caller behind the proxy get told and leave behind, which keys can go past the cap, what does a stale feed still allow, and does a send-only join get only the steps D4 names?"
  - "D2 role checks on every path (lymnet/farmcore, lymnet/farmserve, internal/gatecli, internal/machinecli): are both halves and both blocks checked at placement and at every lease and farm server start, with the order of the added F2 decision and a refusal naming the missing half and machine?"
  - "D8 and leave (lymnet/peerengine/block.go, internal/peercli/block.go): follow block, forget and leave through entry, key lines, role bindings, the open link, a proven later connection (behind a proxy too) and a reboot or machine start."
  - "D5 SSH link (lymnet/peerservice/sshlink.go, internal/peercli/admit.go, join.go, link.go, internal/shellguard/rows.go): is the key line restricted as stated, can a machine or destination name reach ssh, authorized_keys or a shell unchecked, is the confirmed host key pinned, and do the strand and SSH-login refusals and guard rows hold for every verb D1, D5 and D8 name?"
  - "D11 and D10 trust (internal/peercli/join.go, internal/creelengine, internal/creelcli/slackbridge.go): can a release key be pinned or an orch be trusted on any path other than the ones the record allows, including the far side of an SSH join and a name bound before its key was proved?"
  - "D9 and D15 (lymnet/peerengine record, lymnet/farmserve scheduler): is one pool enforced across senders and sizing the RAM root, and does a record written by today's build read as not joined everywhere, with the join dropping old approvals, keys and key lines?"
  - "Leftovers of the removed verbs and vocabulary (messages, help text, docs/gate-farm.md, contracts, stencils, glossary, D16 lines): does any surviving text name a gone verb, an approval or pairing step, or a later part's flag as existing?"
  - "Tests (internal/peercli/cli_test.go, lymnet/peerengine/peerengine_test.go, lymnet/peerservice/meeting_integration_test.go): after the large removals and renames, does each acceptance criterion have a row that exercises it, and did any kept property lose its check or get a loosened one?"
---

Seeded from the decision record, the plan overview and the diff stat. No code was reviewed, so the entries say where to look and imply no verdict.
