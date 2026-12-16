```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points in the board entry.

**Decisions.** The record has no `Added after Discussion` entries, so the goal points come from the board entry's `## Goal` alone:
- **G1** — `lym adopt` names `lym beam start <beam>` whenever it leaves the beam without its orch.
- **G2** — `lym beam create` names `lym beam start <beam>` whenever it leaves the beam without its orch.
- **G3** — No one-step self-driven choice on `lym beam create`. This is an exclusion.

**Changes and what each traces to:**
- **C1** — adopt's down-orch way forward: the `downOrchWayForward` and `PrimeBeamWayForward` fields, the `OrchLive` seam and its hub fill in `deps.go`, and the `prime_beam_way_forward` field in `adoptFields`. Traces to G1.
- **C2** — `heldBeamWayForward` now also names `lym beam start <slug>`. Traces to G1: the held beam's dobby and orch are not started, and `beamUp` starts the orch even when `ownLanding` holds the beam (`internal/orchcli/start.go:549-572`).
- **C3** — Adopt's comments, its help text in `cli.go`, `doc.go`, `docs/overview.md` and the tests in `adopt_test.go` and `cli_test.go`. Forced by C1 and C2.
- **C4** — `orchNextStep` in `create.go`, the `OrchDown` seam, and `beamOrchDown` with its file header in `orchview.go`. Traces to G2.
- **C5** — beamcli's `doc.go`, its create help text, `docs/overview.md` and `create_test.go`. Forced by C4.
- **C6** — The create help text drops existing sentences, and so does adopt's. Examples: create's "The entry's title, brief and labels are board writing, so the verb makes no entry", its "It is recorded in the run's seed" and "once its landing and run watch are settled"; adopt's "with its output on this terminal" and "Nothing is detached and no record is written". Forced by C3 and C5: `cmd/lym/clitree_test.go:280` enforces `maxLongBytes` on `Long`, and the summary says both pages sat just under the 2000-byte cap. The added text needed room, so I raise no scope finding.
- **C7** — The doc comment of `resolveBeamAccount` in `internal/beamcli/deps.go:97` became `resolveBeamAccountresolves afresh…`. Traces to nothing and is not forced: the function is untouched and the rest of the hunk only adds `OrchDown`.

**Decisions and the changes that build them:**
- **G1** — built by C1 and C2, with C3 forced.
- **G2** — built by C4, with C5 and C6 forced.
- **G3** — no change adds a one-step choice, so the exclusion holds.

**Findings:**

1. **MEDIUM, scope** — `internal/beamcli/deps.go:97`. The diff makes an edit no goal point asks for: it deletes the space after `resolveBeamAccount`. The doc comment now opens with the non-word `resolveBeamAccountresolves` instead of the function's name. Evidence: the diff hunk at `003-internal-beamcli.diff`, lines 554-555 of the persisted diff, and the grep showing `deps.go:97`. Fix: restore `// resolveBeamAccount resolves afresh the Claude account the orch of the beam slug runs under.`

No goal point is left unbuilt, and none of the other changes adds scope.

Tool calls:
1. `grep` of `internal/clihelp` for `2000`, plus base help sizes: to check whether the help shortening is forced. The context lacked the help cap.
2. `grep` for `2000` or `maxLongBytes` across `internal`: to find the cap. It found nothing relevant.
3. `grep` for `len(.*\.Long)`: this found the cap check at `cmd/lym/clitree_test.go:280`.

I created no throwaway repositories.
