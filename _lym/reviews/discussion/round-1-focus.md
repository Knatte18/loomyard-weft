---
round: 1
focus:
  - "Unpinned tool facts: D8 (sshd Match User with AuthorizedKeysCommand and the wrapper), D10 (systemd user units, enable-linger, schtasks at logon with highest privileges, WSL NAT port proxy refresh) and D12 (`tailscale status --json` fields, listening on tailnet addresses). For each, settle whether the record states an observed result and where it is pinned (test, recorded command output or documentation), or only states the behavior."
  - "D12 and D16 attack surface: the peer service accepts offers from any tailnet member and installs releases. Settle whether the named pending-offer cap and age and the trust-key condition for installing are stated with values or left to Plan, and whether each bound covers what the new edge lets through."
  - "D13 release-key pin on yes and offers with no release key: settle whether the bound closes the path where a first offer sets the trust root, and whether D16's trusted key and D13's pin agree on a machine with no pin."
  - "D8 and D9 guard changes: the policy directory becomes operator-writable, authorized_keys is left empty, and the setup reruns less often. Settle whether each removed or downgraded guard states what it can now let through and what bounds it, including the older-root-step and older-farm-lym cases."
  - "Deferred research: places where a fact the design rests on is left for Plan or an implementer to find (named counts in D12, the module's package split, whether the farm user's lym keys mode exists on installed machines, D7's provisioning of two go.sum files). Settle which are real unknowns the record must answer with evidence."
  - "Acceptance criteria coverage: D10's Windows logon task, D16, D18 and D2's farm-layer contents. Settle whether each names its figure, doc statement or test intent and tier, and whether any measurement command is named without evidence it reaches the changed path. Also check for narrow per-case tests that one broad test could hold."
  - "Leanness and relocation: Decision rationale or Auto-mode assumptions narrating deliberation that belongs in support-log.md, and Constraints or Open risks that restate Decisions. Apply the completeness-before-leanness test before any move."
---

Seed focus for round 1. Entries name where to look. They set no severity and state no verdict.
The Open risks lines on creel machine mail and later root steps are questions for the parent and fall in the `decision` class if they are raised at all.
