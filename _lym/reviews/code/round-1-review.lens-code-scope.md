```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the goal points in the decision record.

**Decisions.** The answer key is the decision record alone. Its `## Goal` board entry has no `Added after Discussion` entries.
- **G1:** make `report landed --slug <derived slug>` and its `--extract` finish in seconds for older derived slugs.
- **G2:** a candidate fix, skipping the derived landing join on the `--extract` path. The entry offers it as one of two alternatives, not as a requirement.
- **G3:** a candidate fix, bounding the time join's board read while the one-slug listing still agrees with the listing of every slug.
- **G4:** read the `c5686f971` commit message first, because a one-slug listing can already differ in two mis-join cases. This is a caution, not a change it asks for.

**Changes, each traced to a goal point:**
- **C1. Lazy board history** (`boardhistory.go`: `listBoardHistory`, `readNext`, `readRest`, `doneAfter` now returning an error, and the `unread` field). Traces to G3, and through it G1.
- **C2. `windowCommit`** (`landings.go:502-524`): a window asks the board for its close only once it holds an unclaimed commit. `joinTime` now returns an error, and `readLandings` calls `readRest` before `readOlderLabels`. Traces to G3.
- **C3. No labels under `joinOnly`** (`assemble`, `landings.go:571-578`; the `Options.joinOnly` doc). Forced by C1/G3: `labelsAt` needs every listed commit read, so keeping labels under `joinOnly` would undo the bound. `ListLanded` reads only `Commit` and `Committed`, so nothing it uses changes.
- **C4. `joinSlug` and `mayClaim`** (`report.go` `Options.joinSlug`; `joinTime`'s second pass; `landed.go:110` passes `only`). Traces to G3's agreement half. Without it, a full read would still be needed to find other slugs' windows that clash with the listed slug.
- **C5. Doc comments** (`doc.go:134-139` and `:209-215`, the `ListLanded`, `readLandings`, `joinTime` and `assemble` docs, and the `boardHistory` type doc). Forced by C1–C4.
- **C6. New `TestListLanded` row and the `unreadBoard` assertion** (`landed_test.go`). Forced by C1–C4 as their test.

**Goal points, with the changes that build them:**
- **G1:** C1–C4. The `--extract` path goes through the same `ListLanded`, so it is covered too.
- **G2:** none. This is no finding: the entry lists G2 and G3 as alternative candidates, the diff takes G3, and `summary.md` "Design decisions" says why it kept the join on the extract path.
- **G3:** C1, C2, C3, C4.
- **G4:** none needed. The diff does not widen the two known mis-join cases.

Findings: none. Every change traces to G3 (and through it G1), or is forced by a traced change. No goal point the entry requires is left unbuilt.

Tool calls: none. I made no throwaway repositories.
