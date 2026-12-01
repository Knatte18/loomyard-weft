---
round: 1
focus:
  - "internal/creelengine/server.go and peer_linux.go: does the cross-hub-only refusal cover every case D8 names (peer inside another hub's area, unreadable or gone process, pidfd POLLIN or POLLHUP checked after the /proc reads), with no path that serves another verb as EXTERNAL?"
  - "internal/areaengine/inside.go: do the scope-name builder, parser and inside test match whole names only (no key-prefix confusion, kind and decimal pid forms), strip a trailing ' (deleted)', and require Seccomp_filters of 1 or more?"
  - "internal/hubregistry/hubregistry.go: machine record move into the hub directory, old-record fallback only outside an area, shared lock opened read-only inside an area, lock-file creation, and registry entry drop only when the area file is gone and no scope holds a process; are failure paths and races handled?"
  - "internal/creelcli/hubdirectory.go, hubsverb.go and internal/creelengine/outbound.go: does an area hub resolve from its registry entry alone, never its Bolt shortname file or origin remote; does the outbound worker start no other hub's daemon inside an area and no area hub's daemon outside one?"
  - "internal/hubgeom/creelgeom.go, internal/lymtemp/root.go and internal/creelengine/geometry.go: are the creel root and hub directory created 0700 and refused unless real directories owned by the user, and is the socket path creel/<shortname>-<h>/creel.sock?"
  - "internal/creelengine/server.go bind path: the old-placement daemon wait on a held hub lock; does it end on the binary-replaced exit without a deadlock or a second bound daemon?"
  - "Scope against the decision record: changes in packages outside its listed set (internal/lymtemp, internal/reedcli, internal/testkit, test files in battencli, beamcli, loomcli, orchcli) and docs/overview.md; are they licensed by the record or needed by the move?"
  - "pattern/PATTERN-agent-addressing.md and pattern/PATTERN-lym-files.md: do they carry D17's two changes, and do the new doc comments and docs avoid naming the tooling that wrote the change?"
  - "New tests across areaengine, creelengine, hubregistry and creelcli: tautological expectations, duplicates of existing coverage, and uncovered new behavior."
---

Seed focus drawn from the decision record's D3, D8, D6 and D17 scope against the changed packages.
