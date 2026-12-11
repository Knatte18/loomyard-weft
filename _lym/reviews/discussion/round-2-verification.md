---
round: 2
entries:
  - key: end-relaunch-trusts-tent-written-pane-id
    status: closed
    finding: R2
    reason: "Overlay fix (no commit; fix_scope overlay) to decision-record.md D3: the broker hands reed the record's binding as the end's pane and the relaunch's previous pane so killReplacedOwnWindowPaneLocked (spawn.go:94-101, checked) never reads reed.json paneId, reconcile spares every record-bound pane, resume restores bindings from live pid-matching records, the Bound names paneId, cmd and Held as tent-writable with session-only reach and a lym reed remove way forward, and the paneId-rewrite tmux step stays (criterion lines 346, 348)."
  - key: identity-record-no-key-or-freshness
    status: closed
    finding: R1
    reason: "Overlay fix to decision-record.md D2: records filed as <socket key>/<guid> under a lymdirs directory, the broker scans its server's key for the pane id and live pid, records hold the writing engine's worktree, reed creates records only at add and binds only records of its own anchor and server, and the tmux-tier criterion adds the GUID-rewrite-then-resume step (line 347)."
  - key: gated-run-not-expressible-in-request
    status: closed
    finding: R3
    reason: "Overlay fix to decision-record.md D5 and Scope: webster (state file persists batches, partition.go:50-64 checked), loom-step (seat tables, burler review/fix, runnerMasterStarter) and loom-arbiter each list what they read with code citations and run whole in the host runner; burler under loom is served by loom-step and standalone lym burler run is refused (burlercli/run.go:168-177 reads a caller-named profile, checked); both unverified lines are gone."
  - key: orch-loom-driver-start-no-request-form
    status: closed
    finding: R4
    reason: "Overlay fix to decision-record.md D5: a named loom-driver kind runs startLLMDriverArm (loomcli/start.go:82, checked) with its NameOverride and Requires (driverspec.go:60,63) inside the runner, Scope lists loom's LLM driver start among the gate kinds, and the broker-table criterion serves it for an orch parenting the run and refuses it for another slug's task (line 333)."
  - key: prompt-directory-unguarded
    status: closed
    finding: R5
    reason: "Overlay fix to decision-record.md D5/D7: the prompt and result live in a new internal/lymdirs broker run directory that D7's guardedPaths list, Scope and the D7 criterion's write-grant row (line 357) name, and the size line now cites maxRequestBytes 1 MiB (protocol.go:63) and the daemon's refusal (server.go:268), both checked."
  - key: connect-check-wrong-sites-revival-unguarded
    status: closed
    finding: R6
    reason: "Overlay fix to decision-record.md D7: the guarded-path probe and connect/bind check run at every check start outside a tent (launchWithTenter's checkSessionStart, revivalLine's check start called from reedcli/battencli/areacli, codeRunConfinement), with guarded paths passed where tenter.go:90 and :182 pass nil today (checked); D5 reads 'with D7's check'; the D7 criterion adds revival rows for tmux-<uid> and the identity directory (lines 353-354)."
  - key: other-existing-socket-grant-missed
    status: closed
    finding: R7
    reason: "Overlay fix to decision-record.md: D7's host side lists the sockets present in each checked directory and the probe connects to each, refusing by socket name; the Bound adds a TMUX_TMPDIR lym's process does not see beside the -S path; the Goal is narrowed to the directories D7 checks; the D7 criterion adds the single-socket-file grant row (line 355)."
  - key: join-loses-gate-verdict-output-set-superseded
    status: closed
    finding: R8
    reason: "Overlay fix to decision-record.md D5/D6 (fixed differently, justified): the runner records outcome and gate verdict in the D7-guarded broker run directory rather than the tent-writable .lym run dir, list answers it, the join finds runs by id or output-file set and finishes only on a recorded result, the runner runs the attach probe with superseded-strand removal (attach.go:200-205, checked) before an ungated start, and a failing-gate tmux step is added (line 343)."
---
