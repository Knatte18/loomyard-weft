```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked the record's bounds, guarantees and claims about existing code.

**Claims attacked**
- D2 bound "a copy of a two-origin template runs the same git commands per copy as today": held. `copyTemplate` (`internal/hubforge/template.go:449-465`) adds nothing for a two-origin base, and D2 changes only the one-repository path.
- D2 claim "`internal/fabricengine` builds several [one-repository hubs] through one helper": held. `newBroadOneRepoHub` has two callers, `broadsquash_test.go:39` and `broadarchiveexpiry_test.go:55`, and both start from a pairless one-repository hub.
- D2 bound "a template carries no default-branch option" (Q8: the counted calls pass none): held. Every `NewOneRepoHub` call in the seven packages passes `hubforge.OneRepoOptions{}`.
- D3 claim "no second-clone start hub in the seven packages has a second copier", and its five sites: held. The grep shows exactly those five `CloneSecond` sites. `broadsquash_test.go` lines 36 and 39 start from different hub kinds.
- D3 path where a test copies a template and then calls `CloneSecond`: held. `CloneSecond` (`internal/hubforge/hub.go:341-350`) clones from `h.CodeBare`/`h.RecordsBare`, which the copy has rebased.
- D8 claim "the builder-cap test prints the count only when it is over the cap": held. `internal/testkit/scankit/buildercalls.go:91-99` returns silently at or under the limit and otherwise prints the total.
- D9 / criterion that after part 4 the index entry reads `acted-on`: held against the test. `researchStatusWords` (`cmd/lym/researchpreamble_test.go:37`) leaves out `acted-on`, so an index outcome opening with `acted-on` passes.
- D7 guarantee "both runs … differ only by the part's own change": broken on the host (F-BB1).
- D7 guarantee "a `measured` time from that run shows the gate ran it": broken by a concurrent run (F-BB2).
- D7 / Open risks: a catch-up between the runs goes to the parent: held as a bound. A fall that a landing could account for is the parent's to judge.
- Constraint "a tier 2 gate run selects tiers 0 to 2 together": not verified. No tracked `gate.yaml` turned up in the one search I made.

**Findings**

F-BB1 — MEDIUM, design, `_lym/discussion/decision-record.md#D7`
- **Summary:** D7's command `lym gate test --tier 2 --no-carry <the part's packages>` names no `--host`, so the before and after runs can land on different machines. Then they differ by more than the part's own change.
- **Counterexample:** with `beam.gate_host` at `auto` or `farm-first`, the before run goes to a farm slot on another machine and the after run runs locally. That is a different machine, git build and masked home.
- **Evidence:**
  - D7 says it follows "the study's method", but the study ran with `--host local` (`docs/research/test-git-call-sources.md`, Method block).
  - `lym gate test --help` line 39 lets `--host` override `beam.gate_host` with auto, local, farm or farm-first.
  - `package_costs` latest entries record differing hosts: `neve` and `septim` in this hub's report.
- **Fix:** name `--host local` in D7's command, the D7 criterion and the D2 `internal/battencli` criterion, and have each part state the `host` of both entries.

F-BB2 — LOW, design, `_lym/discussion/decision-record.md#D7`
- **Summary:** the `latest` entry D7 reads is the newest kept record of that package and tier from any slug, and `measured` is that record's start time. Another run of the same package can therefore replace the part's figures, and the part records nothing that lets a reviewer tell the two apart.
- **Counterexample:** another task's tier 2 gate call that covers `internal/battencli` starts after the part's run and finishes before the part reads `lym gate report`. `latest` then shows that run's cost and `measured` time.
- **Evidence:** `internal/gatecli/report.go:311-314` keys `latest` by package and tier only and keeps the record with the later `record.Start`, whatever its slug or host.
- **Fix:** read the figures with `lym gate report --slug <the part's slug>`, and state each run's start beside its `measured` time.

I created no throwaway repositories.

Tool calls:
1. Read `internal/gatecli/report.go:286-320`, `internal/testkit/scankit/buildercalls.go:85-100` and searched `_lym` for gate config: my context lacked how `latest` is chosen and the cap's print condition.
2. Read `CloneSecond` and searched tracked files for `gate.yaml` tiers: my context lacked whether `CloneSecond` works on a template copy and the tier selection behind the Constraint.
