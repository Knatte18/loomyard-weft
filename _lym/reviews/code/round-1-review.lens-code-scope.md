```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the goal points of the amended board entry.

**Decisions.** The decision record has no `## Decisions` headings and no `Added after Discussion` entries, so the goal points of the board entry's `## Idea` are the measuring stick:
- **G1:** find the loop or slow walk in `--extract`.
- **G2:** make it finish in seconds on a landed slug.
- **G3:** add a test over an archive tag.

**Per change:**
- **C1** traces to G1 and G2. `ListLanded(src, only)` lists and reads only the tags of the one slug, and the `reportcli/landed.go:129` caller passes `slug` (`internal/reportengine/landed.go:66-72`).
- **C2** traces to G2. `earliestLanding` and the `Since` fold bound the derived run's join to the slug's span (`internal/reportengine/landed.go:105-122`, `:156-183`).
- **C3** traces to G2. `joinOnly` skips the batten index, `readSources` and `readOlderLabels`, which the join of one slug also pays for (`report.go:87-93`, `runs.go:192-198`, `landings.go:174-178`).
- **C4** is forced by C2. `walkTagHistory` and `opensPair` are pulled out of `taskCommitBelow` so `earliestLanding` can share the paged walk, and that forces the rename `firstTrailerPage` → `firstHistoryPage` (`landings.go:47-50`, `:252-295`).
- **C5** is forced by C3. The `readSources` helper gathers the per-run reads under one `!opts.joinOnly` guard, and `LLMSteps` initialisation moves into the row literal (`runs.go:180-232`).
- **C6** is forced by C1 to C3. These are the doc comments: `doc.go:208-210`, the `Options.joinOnly` comment in `report.go:19-23`, and the `ListLanded` doc.
- **C7** traces to G3. It adds two `TestListLanded` rows over archive tags in the fake repository, with assertions on unread tag commits and on bounded walks (`landed_test.go:106-156`).

**Per decision:**
- **G1:** built by C1 to C3, which remove the whole-history join and the reads of every other tag.
- **G2:** built by C1, C2 and C3, but only in part (finding 1).
- **G3:** built by C7.

No change lacks a trace, so there is no unrequested-scope finding.

**Findings**

1. **MEDIUM, class `decision`.** Location: `internal/reportengine/landed.go:105-122`, with the evidence in `_lym/landing/summary.md` under Figures and Design decisions.
   - **Summary:** G2 is only partly built. An indexed slug now finishes in 0.22 s, but a derived landed slug still takes 12.2 s (`agent-builds-trimpath`) to 41.6 s (`drift-child-error-in-halt`). The summary counts 908 of 1764 tags as derived.
   - **Writer's account:** the summary's "Design decisions" says this cost was left on purpose. Bounding the per-commit board parse would let the listing of one slug disagree with the listing of every slug.
   - **Mitigation:** both slugs the board entry names are indexed, so the reported hangs are fixed. I checked this: `archive/landlock-trial-binaries/e6986d5ca33f` and `archive/old-layout-hub-way-forward/6d77bf75c835` in `loomyard-weft` each hold `_lym/kept/index-row.json`.
   - **Fix:** leave the code in place and defer to the run's parent. The parent rules whether tens of seconds on an older derived slug meets "finish in seconds on a landed slug", or files a board note for bounding the board parse of the time join.

**Tool calls**
1. `ls` and `[ -d ]` to find the records repository; my context did not have its path.
2. `git for-each-ref` on `loomyard-weft` tags with a glob; it returned nothing, because the pattern missed the `archive/` path.
3. `git for-each-ref` over all refs, grepped for the two slugs the board entry names, to find their archive tags.
4. `git ls-tree` at both tags, to check whether each holds an index row (indexed) or is derived.

I created no throwaway repositories.
