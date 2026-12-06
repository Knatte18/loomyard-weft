```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches, and whether each is covered.

**Per change, the set found:**

1. **New `request_unpointed` condition in `orch-role.md`.**
   - `prompt.go` `RenderRoleFile` fills it: covered.
   - The `orch-role.md` header comment and the `orchrole.go` `Role` doc name it: covered.
   - `contracts/stencils/markers_test.go:38` lists only value markers. The four request conditions were never listed there either, so nothing is owed.
   - `prompt_test.go` asserts it renders. That assertion pins static prose, which is the tests lens's question.
   - The fallback line tells the orch to read the file "whose opening lines name that mail". The openings of `role-record-review.md`, `role-code-review.md`, `role-drift-judge.md` and `role-row-reached.md` each name their mail tag on line 5: covered.
2. **Four new on-demand files: `role-run-calls`, `role-findings`, `role-chases`, `role-cold-agents`.**
   - Each is embedded and in the `orchrole.go` `OnDemand` map: covered.
   - `contracts/stencils/registry_test.go:29` and `prompt_test.go` loop over `OnDemand` and check the heading, unfilled markers and that `orch-role.md` names the file. Each new file opens with its comment and a `# ` heading and is named in the pointer list: covered.
3. **Sections moved out of `orch-role.md`** (Escalations from a child, Questions from a run's agents, Fixing a run, Which role can do what, Where a finding goes, the orch-rules mechanics).
   - Updated: the Investigating a stop reference, the Working rules relay line, `role-intake.md` lines 16 and 21, and `role-chases.md` naming `role-run-calls.md`.
   - Grep finds no other reference to these section names in `contracts`, `internal`, `docs`, `pattern` or the stencils.
   - Inside `role-run-calls.md`, "the role's Investigating a stop", "the role's Messaging" and "Fixing a run below" all resolve.
   - "released as the run loop and `role-autonomy.md` say" at `role-run-calls.md:160` leaves the run loop unqualified: see finding 2.
4. **Sections moved out of `role-autonomy.md`** (Chases, the piecer and triage-agent details, A drained beam).
   - `role-autonomy.md:44` points to `role-cold-agents.md`, `orch-role.md` points to `role-chases.md`, and the `role-beams.md` pointer now names `[beam drained]`.
   - `role-autonomy.md:54` still mentions `[beam drained]` as an example and stays true.
   - `docs/overview.md` lines 2212–2240 and line 930 describe this behaviour without naming the sections, so they stay true.
   - `role-cold-agents.md:22` says "your Releasing notes pass", a section of `role-autonomy.md`, without naming that file: see finding 2.
5. **`roleRequests` semantics in `rolerequests.go`.**
   - `paths.go:38` is the only caller. The `paths.go`, `state.go` and `orchengine/doc.go` comments are updated: covered.
   - `battencli/overview.go:552` calls `PrimePaths`, but `Requests` is lazy and the overview never renders, so nothing changes there.
   - `docs/overview.md` lines 1698–1713 describe the request keys and say nothing about the orch's pointers, so no doc is owed.
6. **Removed `settablePerTask`.**
   - Its only use was in `rolerequests.go`. `HubOnlyWayForward` stays in use in `configreg` and `configengine`.
   - None of the four request keys is hub-only; `driftengine/config.go:217` lists `diff`, `key_patterns`, `volatile_files` and `volatile_keys`: covered.
7. **Repository rules.**
   - PATTERN-config-layers' per-task lookup rule (`pattern/PATTERN-config-layers.md:136`) covers only the listed `beam.*` keys, and `runprofile.Load` is allowed: no violation.
   - PATTERN-config-key-names: the new prose names keys in full (`beam.piecer_timeout_min`, `board.default_recipe`): covered.
   - PATTERN-code-conventions' named-constants rule: see finding 1.
8. **Declared PATTERN changes:** the directive declares none, so nothing is owed.
9. **Commit messages and departures:** commit 6911d4556 carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is required.

**Findings:**

1. **BLOCKING · design** — `internal/orchcli/rolerequests.go:26`
   - **Summary:** `statusAbandoned = "abandoned"` declares in `orchcli` a board status that `boardengine` already writes as a bare literal at `internal/boardengine/siblings.go:84`. The name now has two homes, which breaks PATTERN-code-conventions: "one named constant, declared once and referenced everywhere, never a repeated literal".
   - **Fix:** declare `StatusAbandoned` once in `boardengine`, beside `StatusDone` in `store.go` and `StatusDraft` in `draft.go`, and use it from both `siblings.go` and `rolerequests.go`.
   - **Evidence:** `pattern/PATTERN-code-conventions.md` "Named constants"; `rolerequests.go:26` and `:128`; `siblings.go:84`.
2. **LOW · consistency** — `contracts/orchrole/role-run-calls.md:160` and `contracts/orchrole/role-cold-agents.md:22`
   - **Summary:** two moved references no longer resolve from their new file. "released as the run loop and `role-autonomy.md` say" means the run loop in `orch-role.md`, and "your Releasing notes pass" means the section of that name in `role-autonomy.md`. Neither names its file. The other moved references say "the role's …" or name the file, and the change description claims every cross-reference now names the file its section lives in.
   - **Fix:** write "the role's run loop" and "your Releasing notes pass in `role-autonomy.md`".
   - **Evidence:** `role-run-calls.md:160`; `role-cold-agents.md:22`; `_lym/landing/summary.md`, Design decisions, third bullet.

**Tool calls:**
1. Grep `docs/overview.md` and the `_test.go` files for orch-role names, and list `contracts/orchrole`: to find tests and docs on the role layout, which the manifest lacked.
2. Grep `markers_test.go` and `registry_test.go` for orchrole use, `docs/overview.md` for the orch role, and stencils for the section names: to check which tests and docs assert role files or markers.
3. Read `markers_test.go` lines 25–50, grep `docs/overview.md` for the request keys, and grep `pattern/` for "request mail": to check the marker-test scope and the docs on the request keys.
4. Read `docs/overview.md` lines 1695–1720: to check whether the docs describe the orch's pointer rendering.
5. Read `docs/overview.md` lines 2212–2240 and grep it for chase and drained-beam text: to check whether the docs place the moved role-autonomy sections.

I created no throwaway repository.
