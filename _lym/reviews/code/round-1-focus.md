---
round: 1
focus:
  - "internal/reedengine/identity.go and its call sites (strand.go add/remove/dead-name reclaim, spawn.go launchStrandLocked, reconcile.go, hold.go, killStrandPanes, clearAllPaneBindings): does a record get written only at add, never at resume, replay or relaunch, and is the binding set and cleared only on a record whose worktree is the engine's anchor and whose socket is its own server? Is the write atomic and under withOpLock, and does clearConflictingPaneBindings leave the record alone?"
  - "internal/reedengine/panebin_enforcement_test.go and any new bind site: does the enforcement test name every new place the binding is set or cleared?"
  - "internal/shuttleengine/tenter.go and tenterreach.go: does guardedPaths hold the identity dir, broker run dir, both tmux socket dirs, reed's socket dir and creel's hub socket dir, without shuttleengine importing hubgeom? Do launch, revival (RevivalWrap, signature unchanged) and code-run confinement all run the canary check outside a tent and pass their computed guarded paths, and does a confinement resolved inside a tent (tenting.Inside) make no canary?"
  - "D8: with shuttle.tenting off, does no D7 check run, and is the in-process reed path with LYM_TENTED unset unchanged?"
  - "internal/tenting/sockets.go and internal/reedcli/socketprobe.go: does the hidden probe verb connect to each canary, each listed socket and reed's socket, and bind in each guarded directory? Are canary creation (mode 0700 for a missing dir), cleanup, and error paths correct, and does the refusal name the path or socket and the _tenter/ grant to narrow?"
  - "internal/reedengine/socketfile.go exported tmux socket directory resolvers: do they match how tmux resolves TMUX_TMPDIR and /tmp/tmux-<uid>, and are existing callers unchanged in behaviour?"
  - "Tests against the acceptance criteria: TMUX_TMPDIR grant refused for launch, replayed line and code-run outside a tent and the same policy without the grant starts; identity-dir write grant refused on replay; broker-dir grant refused; single socket file grant refused by name; no canary inside a tent. Do the tests still assert what they say, and is any check loosened in tenter_test.go, fixture_test.go or tentcredentials_test.go?"
  - "Scope against the answer key: unrelated edits in internal/pairteardown/reedsession.go, reedengine generation.go, lifecycle.go, panememory.go, replace.go, docs/research/run-time-savings-study.md; and pattern/PATTERN-lym-files.md and the Pattern-Departure trailer, which the record says no longer applies after 71a086ae8."
  - "Comment conventions, package docs (lymdirs doc.go naming both directories, reedengine doc.go), commit messages and recorded departures from the answer key."
---

Seed focus from the decision record and the diff stat; the diff itself was not read in detail.
