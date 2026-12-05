```yaml
lens: leanness
outcome: reported
```

Leanness lens on the language-as-config decision record and support log: what to move or cut.

- **MEDIUM — D5, call-site list.** D5 names specific symbols and how each changes: `gateslot.ScoperRow` "becomes a view … or is replaced", `farmwire.Languages`, `planparser.IsTestFile`, the shell guard pattern and the commentlint marker. That is the call-site enumeration the writer was told not to gather, and it is Plan-Write's work. Under completeness-before-leanness, keep the requirement ("every site in Scope reads its row or its kind's registry; no site compares a language name or extension outside them; results unchanged for the four rows"). Move the per-symbol list to `relevant.md` or `## Notes for the plan writer`.
- **MEDIUM — `## PATTERN changes`, no-op changes.** The `PATTERN-sole-parsers` and `PATTERN-code-conventions` bullets are marked `changes:` but repeat today's overview text word for word. Per the spec, a `changes` bullet prescribes the overview line, so these ask Webster to make an edit that changes nothing. The only real change is to the backgrounds, which the first Notes bullet already says. Drop both bullets and keep the Notes line, or keep them only if the spec requires background-only changes to be listed there.
- **MEDIUM — Acceptance criteria, `Review: D9` bullet.** It asks the reviewer to check that "the support log's question ledger and the Sketch name the rewrite". The support log is not the change's output, and the rewrite is a parent action after approval, so the landed diff cannot meet it. Cut it to "Review: D9 — this run's diff changes no board entry". The per-draft mapping in D9 stays, as the record the parent works from.
- **LOW — Constraints, file-length bullet.** It names `internal/gatecli/counters.go`, but D4 leaves the counters untouched, so the line constrains nothing this task changes. Cut it, or name the gatecli files the scope move does touch without listing them.
- **LOW — Constraints, tallies.** "Holds four rows" and "runs two languages" are counts that go stale. The four-row fact already appears as names in D1 and the D5 criterion. Name the rows and languages without the counts, or drop these lines, since the cited files carry them.
- **LOW — Scope, repeated decisions.** The "Hub-defined languages and hub overrides (see D1)", "test counters … (see D4)" and "A tier0 scan … (D6)" bullets restate decisions. They are short pointers and acceptable, but the long in-scope path list partly repeats the Goal's list of language-aware parts. Trim the Goal to its first and last sentences, since Scope enumerates.
- **LOW — D1 rationale, rejected-alternative reasoning.** The open-map pinning and recombine argument is why hub override was rejected, and the support log's Rejected alternatives already holds it. A one-line rationale ("every non-data field names lym-shipped code; hub tunables already live in gate and language config") is enough.
- **LOW — D9, invented kind names for other tasks.** D9 invents names for other tasks' kinds (`python-checkout`, `uv-python`, `uv-lock`), which settles their design ahead of time. Saying "adds a red-first kind / toolchain kind / dependency kind" keeps the mapping without fixing names those tasks own.
- **LOW — Auto-mode assumptions, YAML pick.** "The table is YAML embedded" appears only as an assumption; D1 implies it only through "the YAML library". Completeness-before-leanness: state it once in D1, and the assumption line can then point at D1.

No tool calls made.
