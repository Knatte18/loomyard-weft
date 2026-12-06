```yaml
lens: fix-affected-set
outcome: reported
```

No findings. The fix covers every site the review's set searches turn up.

- **F5 (docs and comments saying the listener fetches wheels):** I searched `docs`, `internal` and the change description for "listener" next to "fetch", "keeps" or "wheels". No stale site remains. The sites the fixer changed are `docs/gate-farm.md:197`, `docs/python-hub.md:193`, `internal/lymdirs/dirs.go:245` and `:417`, and `summary.md:37`. The other mentions are correct as written:
  - `internal/farmlisten/doc.go:94` has `DependencySource` ("it") do the fetching, which matches the code.
  - `docs/languages.md:116` and `docs/overview.md:1167` use no listener subject.
  - `internal/gatecli/farmdoc.go:167` already says "This machine fetches".
  - The remaining "fetches from the listener" lines are about the farm server binary, not wheels.
- **F6 (the marker layout):** `held/<normalized name>/<version>` appears only in `_lym/landing/summary.md`, and the fixer's edit corrected it. No other doc or comment states the old per-version layout.
- **F4 (the tag rule, `pyNM`):** The sites that describe the Python tag rule are `docs/python-hub.md:196`, the `fittingWheel` and `pythonTagFits` comments in `internal/farmlisten/uvlock.go`, and `summary.md:36`. All were updated; `grep` finds no other site naming the tag set.
- **Left unchecked:** F1, F2 and F3 have no set premise, so I did not search them.

I made four tool calls (the cap is six) and created no throwaway repositories:
1. `grep` for the "listener fetches" sites across docs, internal and the summary, because my context held only the review's named lines.
2. `grep` for the marker layout and the tag descriptions, for the same reason.
3. `grep` for "fetch" in the docs, `gatecli` and `farmwire` that mention the listener or wheels, to catch phrasing the first search would miss.
4. A `Read` of `internal/farmlisten/doc.go` lines 86–97, to see what "it" means at `doc.go:94`.
