Lens fix-affected-set: I checked whether each set-based finding's fix covers every member of its set.

Unchecked findings: none. F1, F2 and F3 have no set premise. F4 names a single entry.

- **F5 (sites claiming every gate is marked):** the search for "each gate"/"every gate" near mark or batch wording in landingshed, landingqueue, pattern, docs and contracts found no remaining overclaim. Both named sites are fixed. `finalize_join.go:2` ("marks its gate") and `:35` (the lone gate after a take) do not claim every gate.
- **F6, F7, F8 (lists of the queue directory's contents that omit the gate mark):** I searched every "move mark" mention outside tests and `_lym`. The rest are `fabriccli` and `landingqueue` text about the move mark itself, not lists of what the queue directory holds. `internal/landingqueue/doc.go:9` already names both marks. No member is missed.
- **F1 (watched-gate sites):** the head-follow sits inside `gateWatched`, so it covers both callers: `checkGate` and `gateChainCommit`. Only the lone case (one member) can carry a stale head moved by the locked merge.

no findings

Tool calls:
1. grep for "each gate"/"every gate" mark claims and for "move mark" listings repo-wide: the context held only the files the review named, not the rest of the repo.
2. grep for gate/join mark wording in the branch's other changed files (`role-landing-halts.md`, `config.go`, `template.yaml`, `finalize.go`): the context had not shown those files' text.

Throwaway repositories created: none.
