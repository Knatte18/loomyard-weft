---
round: 1
focus:
  - "internal/strandbroker/decidegit.go, handler.go, request.go: does the new records request authorize only the session's own records-worktree branch, and can a request name another branch, ref, git dir or argument that reaches the records store beyond that?"
  - "internal/fabricengine/hostgitrequest.go, hostrecords.go, tentrecords.go, recordsgit.go: are the routed commit paths (CommitRecordsPaths, CommitAnchoredPaths with its trailers form, CommitEmptyWithTrailers, Fabric.Commit's weft commit) all switched inside a tent, and does each keep its behaviour outside a tent unchanged?"
  - "Scope against the decision record's Scope ruling: does the diff stay with records own-branch commits, leaving the agent policy grants, Bolt board commits, pulls and the tent check's write probes untouched?"
  - "internal/fabricengine/broadhostgitrequest_linux_test.go and internal/strandbroker/decide_test.go: do the new tests exercise the records path and the denial cases they claim, and do the edits to the existing tests (client_test.go) keep checking what they say?"
  - "PATTERN.md, pattern/PATTERN-strand-broker.md, pattern/PATTERN-tent-git-writes.md, doc.go files: do the declared PATTERN and package-doc changes match what the code now does, with no claim the diff does not land?"
  - "internal/creelcli/hostrecords.go and cmd/lym/main.go: is the new host-side entry wired consistently with the existing host git entry, and do names and comments follow the repository's comment conventions?"
---

Seed focus from the decision record's Scope ruling and the diff's file list.
