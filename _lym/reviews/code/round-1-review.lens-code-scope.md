```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped each change in the diff to the Goal points of the decision record and looked for changes that trace to none and points that no change builds.

**Decisions.** These are the Goal points of the board entry. The record has no `Added after Discussion` entries.
- **G1 (Decision):** each session gets only the folders its role needs, in a domain nested below the hub's.
- **G2 (Design):** narrow to the session's own pair, the Bolt checkout parts it reads, its account directory and the toolchains.
- **G3 (Design):** the design names each folder per role, and how a narrower domain per session sits with D1's one domain per hub.
- **G4 (Design):** a hub without an area runs as it does today.
- **G5 (Probed, "not tried"):** the run finds and names what a session's domain must also grant: the git directory, the account directory, the Bolt parts, the toolchains, and the module and build caches.

**Changes and what they trace to:**
- **C1** `internal/areaengine/session.go` (`NarrowsToPair`, `SessionPlaces`, `SessionRuleset`, `SessionLaunchLine`) and `doc.go`: traces to G1, G2, G3 and G5.
- **C2** `Narrow` in `restrict_linux.go` and `restrict_other.go`, with `Restrict` split through `restrictLandlock`: traces to G1, which needs the nesting.
- **C3** the `rules` verb (`protocol.go`, `supervisor.go`), `HubRulesFromInside` and `callFromInside` (`client.go`): traces to G1. The `hostexits.go` refactor is forced by extracting `callFromInside`.
- **C4** `internal/areacli/session.go`, `cli.go`, `doc.go` and `export_test.go`: traces to G1, and its pass-through outside an area traces to G4.
- **C5** `internal/shuttleengine/areasession.go` and its call sites in `open.go`, `relaunch.go`, `accountrelaunch.go` and `run.go`, plus `doc.go`: traces to G1. Wrapping only inside an area traces to G4.
- **C6** `PATTERN.md`, `docs/overview.md`, the probe study's preamble and the `docs/research/README.md` index entry: forced by C1 to C5. The study update is also required by `PATTERN-research-preamble`.
- **C7** `session_test.go` (areaengine), `restrict_linux_test.go` and `areacli/session_test.go`: forced by C1, C2 and C4.

No change lacks a trace. No commit carries a `Pattern-Departure:` trailer, and none needs one.

**Goal points and the changes that build them:**
- **G1:** C1 to C5, but only partly (finding 1).
- **G2:** C1. The own pair is granted. The account directory and toolchains are kept through the area rules outside the hub. The Bolt checkout is granted whole and writable rather than "the parts it reads" (finding 2).
- **G3:** C1 and C6. Roles are named only as two classes, pair-narrowed or hub-wide.
- **G4:** C4 and C5.
- **G5:** C1 and C6, with the folders named in `SessionPlaces`' doc and the overview.

**Findings:**

1. **MEDIUM**, class `scope`, location `internal/areaengine/session.go` (`NarrowsToPair`, the `name.Slug == ""` branch).
   - **Summary:** the Decision says each session gets only the folders its role needs, but every prime session keeps the hub's whole domain, whatever its role (intake, triage, any slug-less strand). Only task-worktree sessions are narrowed, so G1 is built for part of the sessions only.
   - **Evidence:** `session.go:350-352` in the diff (`if name.Slug == "" { return false, nil }`); the `docs/overview.md` hunk ("every session of the prime keep the area's whole domain"); the decision record's Goal, `## Decision`.
   - **Fix:** narrow prime sessions to the folders their roles need, or record the prime exemption as a parent decision.

2. **MEDIUM**, class `scope`, location `internal/areaengine/session.go` (`SessionRuleset`, the folders loop granting `writable` on `places.Bolt`).
   - **Summary:** the Design asks for "the Bolt checkout parts it reads". The diff grants the whole Bolt checkout with every right but connect, write included. That covers the hub's config, board, specs and run records, not only the parts a session reads.
   - **Evidence:** `session.go:407-414` in the diff; the `SessionPlaces.Bolt` doc; the summary's "The Bolt checkout and the git common directories are granted whole"; the decision record's Goal, `## Design` ("the Bolt checkout parts it reads").
   - **Fix:** grant the Bolt subpaths a task session reads, read-only, and write only where a session's own verbs write.

I made no tool calls and created no throwaway repositories.
