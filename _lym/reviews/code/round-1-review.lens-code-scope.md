```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's goal points and checked that each goal point is built.

**Decisions** (the record has a decision record alone, with no `Added after Discussion` entries and no `## Rulings`):
- **G1**: ship the profile `driver` in lym's shipped profiles, beside `research`. It is research with a `sonnet[medium]` writer, `report_dir` `docs/research`, drift off and the same review bounds.
- **G2**: `lym board profiles`, the profile docs and the board policy's profile list name `driver` and what it is for.

**Per change:**
- **C1** — `internal/runprofile/template.yaml`: the `driver` block and the header lines on the darn-only profiles. Traces to G1, and the header to G2.
- **C2** — `internal/runprofile/runprofile.go`: the `DriverProfile` constant. Traces to G1, which needs a name for the shipped profile.
- **C3** — `internal/runprofile/doc.go`: the `driver` paragraph. Traces to G2 (profile docs).
- **C4** — `internal/boardcli/cli.go`: the `lym board profiles` help lines. Traces to G2.
- **C5** — `internal/heddleengine/board-policy.md`: the profile-list bullet. Traces to G2 (board policy's profile list).
- **C6** — `internal/runprofile/runprofile_test.go` and `internal/boardcli/verbs_test.go`: name lists, the refusal's known list and the `driver` row. Forced by C1.
- **C7** — `internal/fabriccli/roleguard.go` (`benchPairProfiles`, `benchPairAdmitted`, `benchPairWayForward`, comments), `internal/fabriccli/doc.go` and `internal/fabriccli/roleguard_test.go` (`AddFromDriverRun` row): the role guard now lets a driver run's writer add, remove and push bench pairs. Traces to no decision. It is not forced by C1 either: the guard compiles and behaves correctly without it. No commit in the range carries a `Pattern-Departure:` trailer.

**Per decision:**
- **G1**: built by C1 and C2.
- **G2**: partly built, by C3, C4 and C5. `docs/overview.md` is part of the profile docs and is not built (F2).

**Findings:**

**F1 — MEDIUM, scope.** `internal/fabriccli/roleguard.go:163-165`, with `internal/fabriccli/doc.go:180-181` and `internal/fabriccli/roleguard_test.go:428-466`.
- **Summary:** commit f944a2b4b lets a driver run's darn writer add, remove and push bench pairs on the real hub. That widens a sandbox guard on mutating verbs, and the amended entry does not ask for it.
- **Evidence:** the entry's `## Work` names only shipping the profile and its docs (`_lym/discussion/decision-record.md:18-21`). The change description calls the extension "a judgment call made for parity" (`_lym/landing/summary.md`, Design decisions). The range has no `Pattern-Departure:` trailer (`git log` output).
- **Counter-reading:** "It is the `research` profile with a Sonnet writer" (`decision-record.md:13`) could be read to include research's guard rights, and a driver runs things against a real hub. Even so, the entry's own wording of that sameness covers only `report_dir`, drift, review bounds and writer.
- **Fix:** revert the fabriccli hunks, or have the run's parent rule whether the widening is in scope.

**F2 — MEDIUM, scope.** `docs/overview.md:600`.
- **Summary:** goal point G2 asks the profile docs to name `driver` and what it is for. `docs/overview.md` lists the starting profiles and the darn-only ones, `docs` and `research`, and the diff leaves it without `driver`.
- **Evidence:** `docs/overview.md:600` reads "The starting profiles are the ladder `speed`, `light`, `solid` and `wide`, plus the darn-only `docs` for documentation changes and `research` for studies, whose writer commits a report under `docs/research`." `git diff --stat` over the range shows no change to `docs/overview.md`.
- **Fix:** add `driver` and its purpose to that sentence.

I made no tool calls and created no throwaway repositories.
