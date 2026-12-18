```yaml
lens: leanness
outcome: reported
```

Lens: leanness. I looked for content in the decision record and support log that should move or be cut, applying the completeness-before-leanness test.

1. **MEDIUM, Decisions D2, D4, D5 (Rationale): the rationales re-argue alternatives that were not chosen.**
   - Evidence: the spec's compaction rule says Decisions carry Decision and Rationale only, and a rejected alternative goes to the support log.
   - D4's Rationale argues against "A strict kind 2 …" and "a per-worktree cache makes every new run cold".
   - D2's Rationale argues against keeping `${tmpdir}` and a host-side start.
   - D5's Rationale argues against "a lock-built dependency directory … more than a warm per-hub cache needs".
   - The support log's Rejected alternatives already holds all of these. Cut each to the positive reason. For example, D4 would keep only "keeps builds warm and limits planting to one hub", and D2 only "the parent chose tenter's nested directory; the agent cache is a grant both levels reach".
   - No plan requirement is lost.

2. **LOW, Scope "Out" against D1 and D2: the tenter bump and nested-start ownership is stated twice.**
   - Evidence: the Out bullet names `tenter-bump-v0-12-0` and `nested-start-private-tmp-dir` as owners, and D1 and D2 say the same.
   - Keep the Out bullet as a pointer, "owned elsewhere (D1, D2)", or drop the owner names from one of the two places.

3. **LOW, D1 against Open risks: the list of tenter-side changes is written twice.**
   - Evidence: D1 says the tenter-side changes are D7's `except`, D8, D10, D11 and the grants of D4 to D6. Open risk 1 lists the same decisions again.
   - The list goes stale whenever a decision changes. Keep it in D1 and have the risk say "the tenter-side changes D1 names".

4. **LOW, Auto-mode assumptions, first bullet against D4: the bullet restates D4's per-hub versus per-worktree trade.**
   - Evidence: D4's Bound and Rationale already carry that trade.
   - Either cut the bullet or cut the trade from D4's Rationale (see finding 1). It should appear once.

5. **LOW, Open risks, third bullet against D9: the bullet restates D9's rule.**
   - Evidence: "such a hub falls under D9's untented rule" repeats D9's last sentence.
   - The risk itself, that the content of `~/.nuget/NuGet/NuGet.Config` is unknown, is a real unknown and stays. Cut the restatement.

6. **LOW, Notes for the plan writer, third bullet: the bullet duplicates D5.**
   - Evidence: D5's C# item already says "and the farm row's first-run variables".
   - Cut the note, or keep only the location hint and drop the restated requirement.

7. **LOW, Constraints: the `PATTERN-tent-git-writes` and `PATTERN-network-module` bullets restate what D8 and the scope already say.**
   - Evidence: D8's Bound already cites `PATTERN-tent-git-writes`. "the design calls nothing in `lymnet`" already follows from D5 rejecting farm machinery.
   - These are low-value restatements. Keep them only if the gate needs PATTERN compliance named.

Outside my lens, noted briefly:

- **MEDIUM, D9 and its acceptance criterion: the cold-restore measurement names no proof that it reaches the changed path.**
  - Evidence: the rubric's "A prescribed measurement with no proof it reaches the changed path" applies.
  - Nothing shows that a warm hub cache or `.venv` / `node_modules` already in the worktree is absent during the run. An empty agent cache alone does not force a restore.
- **LOW, D2's acceptance criterion: the tier and package are hedged.**
  - Evidence: it says "tier-2 test in `internal/tenting` (or the package the plan names)", which is not a settled tier and location.

I made no further tool calls.
