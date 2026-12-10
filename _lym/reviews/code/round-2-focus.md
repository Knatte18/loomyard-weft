---
round: 2
focus:
  - "_lym/landing/summary.md, `## Measurements`: does the section name the exact `lym gate test` command the runs used (the `cmd/lym` package, its tier and the `--gate` landing key)? Does each row carry a sign, taken from that run's output, that it executed the tier0 `//lym:only parent-align finalize` guards the change moved?"
  - "docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md (outcome near the preamble) and docs/research/README.md (its index entry): the change description says the two before runs ran beside other test runs and the two after runs ran alone. Do these texts either state that load gap next to the 19.4/21.5 s to 7.7/9.0 s figures, or carry before figures retaken at merge base d92d5071905b7639d343a22aacb5ae20e354d017 under matching conditions? Are the description, the study and the index consistent with each other?"
  - "internal/testkit/scankit/scankit_test.go#TestWalk_FileContents and File.AST in internal/testkit/scankit: does a test now ask the same shared File for parser.ImportsOnly first and then for a full parse? Does it assert that the full parse has the fixture's Decls and is a different tree from the imports-only one, so that a regression to first-mode-wins caching would fail?"
  - "cmd/lym/norecoverydeny_test.go#TestNoDeniedRecovery_ScannedSurfaceHasNone and cmd/lym/websterretiredsteps_test.go#TestWebsterRetiredSteps_ScannedSurfaceHasNone: does each `Exts: [\"\"]` text-surface walk have its own scankit.RequireFloor, apart from the combined floor? Does each floor sit sensibly below the current file count of its text roots?"
  - "cmd/lym/norecoverydeny_test.go#moduleDirsWithPrefix: when no internal/ directory matches the prefixes, does the helper now fail the test, rather than return nil and let scankit.Walk read empty Roots as the whole module? Do both callers (norecoverydeny_test.go and websterretiredsteps_test.go) get that behaviour through the shared helper?"
---

The entries cover the open points from round 1 and the fix commits since then, which no fresh reviewer has seen yet: e0afcc0c4 and f99b0deb9, plus any later fix to the measurement and the study text.
