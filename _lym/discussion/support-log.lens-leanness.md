```yaml
lens: leanness
outcome: reported
```

Lens: leanness. I looked for content in the decision record that should move to the support log or be cut. I made no further tool calls.

1. **LOW — D1 Rationale.** The local-survey evidence and the npm-vs-pnpm and vitest-vs-jest comparison are deliberation about options not chosen. The support log's Rejected alternatives and Turn 2 already hold them.
   - Evidence: "the only local JavaScript project uses npm…", "where jest needs `jest-junit` and `ts-jest`".
   - Fix: keep one clause (npm ships with Node and its lock holds URL and sha512; vitest writes JUnit natively) and drop the comparison.

2. **LOW — D3, last paragraph ("Rationale: the counter set was a closed switch…").** It is the history of the defect, not a requirement. The Goal already says D3 to D8 fix table defects. Cut it or move it to the support log's Turn 2.

3. **MEDIUM — D9's Whole list duplicates D8's shared fallback.** D8 moves Python's rule "a changed path is neither inert nor a source file → Whole" into the shared core. So `package.json`, `package-lock.json` and `tsconfig*.json` already force Whole, because they are not TypeScript sources. Only `vitest.config.*`, `vite.config.*` and `vitest.workspace.*` need their own line, since they are `.ts` sources.
   - Evidence: `internal/pythonimpact/doc.go`, "a changed path is neither inert nor a `.py` file, such as `pyproject.toml` or `uv.lock`".
   - Fix: drop the bullet and say the config-file case is the reader's one addition. Otherwise the plan writer may implement the rule twice.

4. **LOW — Tool facts sit in two places.** D11 and D14 cite their sources inline (vitest.dev v5.1.2, pacote `lib/fetcher.js`, cacache `lib/content/path.js`). Constraints' "Facts the design rests on" lists the same sources again.
   - Fix: keep each fact and its source in one place. The decision is the natural place; Constraints keeps only the two facts pinned by test.

5. **LOW — Constraints, PATTERN-tolerant-records bullet.** "not touched; the lock is not a lym record" carries no requirement. Cut it.

6. **LOW — Open risks, D6 / `pyt-septim-farm-trial` bullet.** It is no question for the parent. It restates D6's own bound ("the next Python run fetches… again"). Move it to the support log's Turn 1, which already names the touching entry.

7. **LOW — Open risks, quarry tag bullet.** It repeats D15's last sentence. It may stay as a parent-visible risk, but one statement is enough.

8. **LOW — Notes for the plan writer, last bullet.** "the round-trip repository its docs name is excalidraw" is quarry's concern and changes nothing lym builds. Cut it.

9. **LOW — D2, the type-check paragraph.** It repeats reasoning the support log's Rejected alternatives already holds (the extras registry is Go-or-nothing, a chained tsc leaves no JUnit file). Keep the requirement: `gate.build` with `shared_build: true` on the vitest tiers, and `red_first_shared_build: false`. Trim the "because…" sentences to one.

10. **LOW, not about leanness — Acceptance for D16 rests on an existing test nobody checked.** "the existing shipped-sets test covers it" was not verified in exploration. Either state the intent of a test or drop the claim.

Tool calls made: none.
