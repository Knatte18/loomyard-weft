```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to a goal point of the decision record.

**Decisions.** The record has no `Added after Discussion` entries and no `## Rulings`. The goal points under `## Goal` (decision-record.md:4–6) are:
- **G0:** Close the gap where a park lift and a raddle filing made on different machines' boards meet only in the replay, so the part stays draft.
- **G1:** Call `releaseUnparkedRaddleParts` in the replay against origin's task list from before the replay, and against the store after it.
- **G2:** Read the raddle store after the store files are applied.
- **G3:** Stamp the releases.
- **G4:** The accepted-gap wording in doc.go (park-release paragraph and replay paragraph) is now false and has to go. This follows from G0, because doc.go:587 and doc.go:315–319 state the gap.

**Per change:**
- **C1 — replay.go `Apply` call, `logger` import and `Apply` doc comment** (replay.go:612–618, 465–468). Traces to G1, G2 and G3. The call comes after the store-file loop (replay.go:158–173), which builds G2. The result sets `run.applied`, so a replay that only releases still saves.
- **C2 — new `releaseReplayedRaddleParts`** (raddlefile.go:286–312). Traces to G1 and G3: it reads the store from `boardDir`, runs the release and stamps with `entryTime(now)`.
  - It also passes the commit's entries as a second "before" list, which G1's wording does not name. That second pass still traces to G0: a part the commit files under a park that origin has already lifted is not in origin's entries, so a release judged against origin alone never sees the lift (raddlefile.go:258, `!existed` → continue).
  - G0's first sentence covers a filing and a park lift on different machines in either direction, so the second pass serves the goal the entry states and is not new behaviour. The commit message (8e3282b) and summary.md ("Design decisions") both state it. It needs no `Pattern-Departure:` trailer, because no PATTERN entry is involved.
  - Verdict: in scope, no finding.
- **C3 — `!task.Released.IsZero()` guard in `releaseUnparkedRaddleParts`** (raddlefile.go:259), plus its doc wording "in either" (raddlefile.go:240). Forced by C2's commit-side pass.
  - With the commit's entries as "before", a part that origin has already released and stamped can show up unstamped in "before" while the merged "after" keeps origin's stamp. The `released` field replays as a field (replay.go:227). Without the guard, that part would be released a second time.
  - The direct-write path never leaves a draft with a stamp; the summary claims this and stampReleases/releases (queue.go:78–99) show it. So the guard changes no direct-write outcome. Traced as forced.
- **C4 — doc.go park paragraph (doc.go:319–323) and replay paragraph (doc.go:592).** Forced: this is G4. The old gap sentence is removed.
- **C5 — two new `TestFabricReplay` rows and the `MkdirAll` in the row runner** (replay_test.go:1069–1103, 1153–1155). Forced: these test C1 and C2, one row per direction. The row with the store on origin needs `MkdirAll`, because `raddle/plan/store.json` is nested.

**Per decision:**
- G0 → C1, C2.
- G1 → C1, C2.
- G2 → C1, through the call placed after the store loop.
- G3 → C2.
- G4 → C4.

Every goal point is built by some change.

**Findings:** none. Every change traces to a goal point or is forced by one that does. The commit-side "before" list goes past G1's literal wording but serves G0, and the commit message and summary.md both state it.

Tool calls: none. Context already held the decision record, the diff, the commit message, summary.md and the code cited. No throwaway repository created.
