```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Goal points** (the record has no `Added after Discussion` entries):
- **G1** — a `touches` field; triage fills it when it makes or releases a task, and the orch may correct it.
- **G2** — a started run's paths (branch changes against its parent, plus plan card targets) stand over the recorded estimate.
- **G3** — the sibling notice pairs tasks on overlapping paths, and falls back to labels when either task has no paths, saying so.
- **G4** — `lym board deps audit` lists path-free `depends_on` links and never removes one.
- **G5** — the `ly:board` skill and triage's stencil say: chain on shared paths, and treat a label-only notice as a prompt to fill `touches`.
- **Out of scope** — links a task needs because it builds on another's result stay; the audit marks only candidates.

**Per change:**
- **C1** — `Task.Touches`, `normalizeTouches`, `TouchesKey` in the upsert keys, project refusal, replay field, `cloneTasks`, the upsert help field line (task.go, store.go, replay.go, runlock.go, cli.go:652): traces to G1.
- **C2** — the triage guard lets create and release writes change `touches`, plus the doc lines on it (triageguard.go:217, 241; boardengine doc.go:485, 492): traces to G1.
- **C3** — `Config.RunPaths`, `Board.runPaths`, `expectedPaths`, `runPathsReader`, `branchChangedPaths`, `planTargetDirs` (config.go, board.go, touches.go, boardcli/touches.go, cli.go:202): traces to G2.
- **C4** — `ExpectedOverlap`, `ModuleLabels`, the `addedSiblings` rewrite, the new `Sibling` fields, the `siblingNotice` wording and its move to touches.go, the notice lines in the help texts, the boardengine doc's Siblings section: traces to G3.
- **C5** — `PathFreeLinks`, `PathFreeLink`, `depsCommand`, the PersistentPreRunE skip for `deps`, the boardcli doc lines: traces to G4.
- **C6** — SKILL.md chaining rule and the triage spec's `touches` and wait wording (beam-triage-spec.md): traces to G5 and G1.
- **C7** — `planOffers`, release-offer waits, the `ReleaseOffer.Waits` doc (releaseplan.go): forced by G3 and G5. The orch's draft offer is how the orch chains, and under label-based waits it would still propose label chains against G5's rule.
- **C8** — `triageNotes` waits on `ExpectedOverlap`, plus the `Touches` plumbing through `NoteView`, `triageagent.Note` and `releaseWaits` (dobbytriage.go, dobbyengine/triage.go, dobbyengine/triageagent.go, triageagent/items.go): forced by G5, since triage's stencil can only chain on paths if the waits it is handed are path-based.
- **C9** — the draft-offer stencil wording (autonomy-kind-draft-offer.md): forced by C7's changed waits, and counts as the orch's chaining rule under G5.
- **C10** — the help-text trims to fit the Long byte cap: the upsert notice line shortened, and the recur line losing "a task filed each period" (cli.go:50, 66; commit 8c4edcd): forced by C1's added help line.
- **C11** — the file-length ratchet drops for cli.go (filelength_test.go): forced by C4's move.
- **C12** — tests (siblings_test.go, cli_test.go): forced by C1, C3, C4 and C5.

No change traces to nothing.

**Per goal point:**
- **G1:** C1, C2, C6.
- **G2:** C3 builds it for the sibling notice, release offers and audit; C8 does not apply it (Finding 1).
- **G3:** C4.
- **G4:** C5.
- **G5:** C6, with C7, C8 and C9 forced.
- **Out of scope:** respected. C5 only lists links, and its help text says a builds-on link stays.

**Findings**

1. **MEDIUM, scope** — `internal/beamcli/dobbytriage.go:103-110`. G2 is not built for the waits of a triage line. `triageNotes` judges every other open task by its recorded `touches` alone, and its doc comment (dobbytriage.go:10-11) says "a started run's paths are not read for them". The summary records this as a design decision.
   - **Effect:** a running task that predates `touches` falls back to a shared module label in the triage line. That is the label chain the board entry's Seen section describes.
   - **Evidence:** G2 reads "For a task whose run has started, the board takes the paths its task branch changed …"; diff 004 lines 9-11 and 23-24.
   - **Fix:** give `triageNotes` the run-path reader.
2. **LOW, scope** — `internal/boardcli/touches.go:304-324` (`planTargetDirs`). G2 asks for "the targets its plan cards name", but the diff reduces each target to its directory through `planparser.CardTargetDirs`. A card that names `internal/boardengine/siblings.go` contributes `internal/boardengine`. The run then overlaps every task that touches any file in that directory, which is wider than the record asks.
   - **Evidence:** targetdirs.go:283 ("A path target maps to its own directory"); touches.go:304.

Tool calls:
- grep for "module label" across contracts, plugins and internal `.md` files: the manifest did not list which other stencils carry a label-based chaining rule that G5 would leave stale.
- grep of `role-run-calls.md` and `raddle-proposal-spec.md` for chaining wording: to settle whether the first grep's hits are chaining rules. They are not.

No throwaway repository was created.
