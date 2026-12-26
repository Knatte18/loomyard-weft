---
round: 2
focus:
  - "docs/security.md, the defences it lists for config writes: does the stated reach of what agent sessions, task sessions and the hub's orch are refused match internal/configcli/hubwide.go and the Guards text of internal/configcli/doc.go, and does anything the orch can still write (for example creel.trusted_hubs, landing.deploy, the gate's commands) stand as a risk?"
  - "docs/security.md, Open risks: is every security bound recorded by the documents the page cites present, including pattern/PATTERN-fabric-boundary.md (Weft commits), docs/hub-view.md (Dev mode) and internal/creelengine/doc.go (Sender identity)? Check the method over all cited sources, not only these three."
  - "docs/security.md, What it does not defend against, against Accepted risks and Open risks: does each undefended risk, including a hostile dependency and a compromised provider, stand under one of the latter two, with each fact stated once?"
  - "docs/security.md, Open risks items Edits after vetting and Landing with no human reader: do the cited commit (8b1a16716 or 16a933a1f) and the account of what stands before the main branch (see internal/landingshed/doc.go) match their sources?"
---

The open questions all concern whether `docs/security.md` states its defences and risks as its sources record them.
