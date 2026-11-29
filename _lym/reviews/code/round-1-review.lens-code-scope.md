```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the board entry's goal points and checks every goal point is built.

**Decisions.** The answer key is a decision record alone. Its `## Goal` board entry holds one goal point and nothing else in the record amends it:
- **G1:** give a resumed Master the recorded digests, so its summary can report each batch's deviations, departures, renames and scope guard result. The entry allows three routes: render them into the prompt's progress section, add a `lym webster` verb that prints them, or have lym write the lists into the summary.

The record has no `Added after Discussion` entries.

**Per change:**
- **C1** (`internal/websterengine/render.go`, `RenderProgress` plus the new `progressDigestLines` and `joinedOrNone`): each terminal batch's digest lists now render as indented lines in the progress section. Traces to G1, through the first route it allows.
- **C2** (`webster-template-master.md:70-71`): the stencil tells the Master what the indented progress lines are and that they stand in for a digest it never read. Traces to G1, and C1 forces it.
- **C3** (`webster-template-master.md:354-355`): the summary contract now names renames, and says where each batch's lists come from. Traces to G1, whose "Why it is abnormal" names renames among the lost information. Lines 354-355 send the resumed Master to the progress lines.
- **C4** (`internal/websterengine/template_test.go`, the `TestRenderBatchLists` row): C1 forces it, because the row pins the changed output.
- **C5** (`render.go`, the old inline `(pattern departures: …)` suffix removed): C1's format change forces it, since departures move onto their own indented line.

**Per decision:**
- **G1:** built by C1, C2 and C3; C4 and C5 are forced by C1.

**Findings:** none. No change traces to nothing, and no goal point is left unbuilt.

Tool calls: none; every file I needed was already in the context I started with.
