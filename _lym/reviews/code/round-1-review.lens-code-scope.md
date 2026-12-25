```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (lens code-scope).

**Decisions (goal points; the record has no `Added after Discussion` entries) and what builds them**

| # | Goal point | Built by |
|---|---|---|
| G1 | A run agent's new note with no `project` gets the project of the run's task | C1, C2, C3 |
| G2 | A named project is kept, and an empty one leaves the note in the root | C1 (`namesProject`) |
| G3 | No project, or a done or gone one: files as today | C1 (`openProjectOfRun`) |
| G4 | A run on a beam's own entry gives its notes that beam | C1 (`openProjectOfRun`, `KindProject` branch); from Finalize on, see below |
| G5 | The answer names the chosen project and how to choose another | C1 (notice text), C4 |
| G6 | State the rule once where agents are told to file notes, and have the sampler text follow it | C5, C6 |
| G7 | Operator and orch notes unchanged | C2 (`hubRunSlug` returns "" for them) |

**Changes and what they trace to**

| Change | Traces to |
|---|---|
| C1 `noteproject.go` | G1 to G5 |
| C2 `taskguard.go`: `hubRunSlug` split out of `stampFiledBy`, same behaviour | Forced by G1: a second caller needs the test |
| C3 `writeReporting` payloads in `siblings.go`, and its callers in `board.go` | G1, G2: telling an absent key from an empty one needs the payload |
| C4 `ProjectNotice` in `WriteReport` and `UpsertResult`, and three CLI answers in `boardcli/cli.go` | G5 |
| C5 `loom-fragment-run-limits.md` | G6 |
| C6 `sampler-template-agent.md`, both bullets | G6 |
| C7 `boardengine/doc.go`, `boardcli/doc.go`, `docs/overview.md` | Forced by G1: they describe the changed behaviour |
| C8 rows in `taskguard_test.go`, checks in `verbs_test.go` | Forced: tests of G1 to G5 and G7 |
| C9 batched seeding in `taskguard_test.go` (`5374c14f8`) | Forced by C8's extra seed entries; the commit message says so |

No change traces to nothing, and no goal point is left unbuilt.

**Findings:** none.

**Scope questions I judged, not findings**
- **Project held by a run stays in the root** (`noteproject.go:55`). The entry does not list this case. `checkProjectField` (`project.go:129`) refuses a new member of a held project, so placing the note would make the board refuse a write it accepts today.
- **G4 while the beam's run is live.** The note gets the beam at every pawl row before Finalize. `TestPawlRecipe_HoldLiftsOnlyBeforeFinalize` pins that the hold starts at Finalize. A landing agent's note at or after Finalize goes to the root, for the reason above.
- **Merge with `"project":""` and a removed entry in a project.** The note still takes the removed entry's project (`store.go:1017`). That carry predates the diff, and the entry asks only about the run's default.
- **`contracts/specs/loom-run-calls-spec.md` is unchanged though the entry's `touches` lists it.** Line 90 already says "in the task's project", and the entry asks for one statement of the rule, which C5 gives.
- **Arbiter follow-ups** (`boardNoteFiler`, `drivewiring.go`). lym files these with no strand name and already sets the task's project, so G1 does not reach them.

**Outside my lens:** `docs/research/goal-driven-research.md` recommends this change in its section 9. Its preamble and its index entry still read "nothing has yet acted on the study", which bears on `PATTERN-research-preamble`.

**Tool calls**
1. Looked for the pawl recipe file. The manifest did not hold the beam run's rows. The `cat` failed, but the listing gave the paths.
2. Read `internal/loomrecipe/pawlrecipe_test.go` and searched `docs/overview.md` for the beam rows, to see at which rows a beam's own run holds its entry. My context had only `holdFreeProducers`.

I created no throwaway repository.
