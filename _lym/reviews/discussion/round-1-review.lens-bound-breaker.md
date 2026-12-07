```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I tried to break each bound, guarantee and existing-code claim in the decision record.

**Claims attacked**

- D3 "the farm wire carries … in place of its `VSTest` and `JUnitResults` booleans": **broken**. `VSTest` is not on the wire.
- D3 "no config reinterpretation ships": held.
- D3 "each part that changes a wire message's shape raises `ProtocolVersion`": held.
- D4 "a kind with no seeder seeds nothing; `none` plans on .NET or Python hubs keep today's seeds": held.
- D5 "`ParseMintedCSharpID` moves … its one caller's side": **broken**.
- D5 bound "Go's alphabet stays unscanned, since quarry spells every path in the Go alphabet": held (`PathEntryPath` comment).
- D6 "server removes old `pythonwheels`; wheels fetched again once": **partly broken**, the hub's old fetch directory is orphaned.
- D9 bound "closure misses only computed specifiers, `setupFiles`, read-by-path files and off-suffix tests": **broken** by a nested per-package tsconfig.
- D9 `.js`→`.ts`/`.tsx` and `index` resolution: held for the stated cases.
- D9 Whole on a project-reference `tsconfig.json` (Vite template): held.
- D10 "no readable JUnit file fails, as `python-checkout` does": held.
- D10 "`python-checkout`'s selection is unchanged", together with "the check starts reading `red_first_shared_build`": **broken**. Python red-first's build behaviour changes.
- D10 step 2/3 fallback for a file that fails to load: **broken**. The bound is unstated and the main red case falls to unjudged.
- D10 "classnames relative to the tier's `dir`, which must be vitest's root": **broken** for vitest projects or workspaces. Nothing checks it.
- D11 "the gate never passes `--passWithNoTests`", read against the support log's claim that D10 and D11 don't rest on the filter-miss exit code: **broken**.
- D12 "a root lacking the tarball layout keeps the run local": **broken**. A layout match does not prove a self-contained binary.
- D12 symlinks "travel as uv-python's do": held (`unpack.go` keeps link targets verbatim).
- D13 "reads only entries whose key lies under `node_modules/`": **broken** for nested workspace `node_modules`.
- D13 private-registry `resolved` URL: **unbounded**.
- D14 "`usageMarker` … so a trim never removes them under a run": **broken**. The guard is misattributed.
- D14 "a gitignored `node_modules` never travels": held (the bound is conditioned on gitignored).
- D14 per-run cache over shared read-only content: not breakable from code; the record leaves it to its test.
- D15 "v0.5.0 to `548bf08` holds no change lym adapts to", while pinning v0.6.0: **broken**. The claim covers a different commit from the pin.
- Constraint "the farm machine shares the hub's architecture": held.

**Findings**

1. **MEDIUM · design · D3 (decision-record.md:83)**
   - **Summary:** `VSTest` is not a wire field. It sits in `farmcore.RunFacts`, and `RunBar` holds three counter-kind placement rules that D3 never routes through the counter declarations: `VSTest && ResultsFile`, `VSTest && Invocations>1` and `JUnitResults && Invocations>1`.
   - **Counterexample:** a vitest tier has `JUnitResults` true. Whether it hits `BarResultsInvocations` stays decided by a hard-coded boolean in `farmcore`, not by the declared kind. The next counter repeats the same edit in `farmcore`.
   - **Evidence:** `internal/farmcore/placement.go:68-73`, `:115-119`; `internal/gatecli/farmroute.go:161-163`; `internal/farmwire/runmessages.go:128-130`.

2. **MEDIUM · design · D5 (decision-record.md:109)**
   - **Summary:** `ParseMintedCSharpID` has three call sites, not one: `internal/planparser/targetdirs.go:301`, `internal/planglyph/resign.go:97` and `:132`.
   - **Counterexample:** the `targetdirs.go` call is a C# fallback that runs for every glyph language whenever a member fails to parse. `targetdirs.go` is a go-plan-kind file the D5 scan exempts, so this C#-alphabet branch in shared code survives D5 untouched.
   - **Evidence:** `internal/planparser/targetdirs.go:299-302`, `internal/planparser/glyphref.go:36-39`.

3. **MEDIUM · design · D10 (decision-record.md:188-189, 200)**
   - **Summary:** today no code skips `gate.build` in a red-first checkout. `buildsFirst` reads only the tier's `SharedBuild`, and `redfirstpython` sets no skip. Python tiers set `shared_build: true`, so Python red-first runs the build in the checkout today, despite `docs/python-hub.md:111`.
   - **Counterexample:** a Python hub on red-first. Its `uv sync` build runs in the checkout, where `.venv` is a link to the worktree's environment. Once D10 reads `red_first_shared_build: false`, that build stops. This is a behaviour change on an existing row that the record does not state.
   - **Evidence:** `internal/gatecli/build.go:119-122`, `internal/gatecli/redfirstpython.go:111-118`, `docs/python-hub.md:42, 90, 111`.

4. **MEDIUM · design · D10 (decision-record.md:195-202)**
   - **Summary:** when vitest records no testcase for a file that fails to load, the judgement falls to step 3 (unjudged) or step 1 (fail). That bound is unstated.
   - **Counterexample:** a bug-fix test imports `./newModule`, which only the fix adds. On the base the file fails to load. If vitest's JUnit file holds no testcase for it, a correct red-first reads unjudged, never red. This is TypeScript's counterpart of Python's collection-error-is-red rule.
   - **Evidence:** `internal/gatecli/redfirstpython.go:259-262` (Python counts a collection error red).

5. **MEDIUM · design · D10 (decision-record.md:190-191)**
   - **Summary:** "the tier's `dir` must be vitest's root" has no check and no stated bound.
   - **Counterexample:** a vitest config sets `root`, or uses `test.projects` or a workspace file. Classnames are then relative to each project's root, so after the join no testcase names a changed file. Every red-first falls to unjudged, and the record names no cause. D9 makes npm-workspaces calls whole but says nothing about red-first on them.
   - **Evidence:** decision-record.md:181, 190.

6. **MEDIUM · design · D9 (decision-record.md:167-181)**
   - **Summary:** D9 reads `paths` only from the tier dir's `tsconfig.json` and goes Whole only for another `tsconfig*.json` directly in the tier's `dir`.
   - **Counterexample:** `packages/a/tsconfig.json` maps `@a/*` to `src/*`, and the root `package.json` declares no `workspaces`. A test imports `@a/util`. The reader treats it as a package and adds no edge, so a change to `packages/a/src/util.ts` selects too few tests. The bound list does not name this case.
   - **Evidence:** decision-record.md:176, 179-181.

7. **MEDIUM · design · D11 (decision-record.md:214), support-log.md:43-44**
   - **Summary:** the support log says D10 and D11 do not rest on vitest's exit code for a filter miss. Narrowed computed calls do rest on it.
   - **Counterexample:** a hub has two vitest tiers with different `include` globs. A narrowed call passes the changed test files to both. The tier whose globs match none of them reports no test files, and vitest exits non-zero, so the tier, and the call, fails. A Python tier whose markers select none of the scope's tests passes with zero tests (`docs/python-hub.md`).
   - **Evidence:** decision-record.md:214; support-log.md:43-44; the `docs/python-hub.md` pytest section on zero tests.

8. **MEDIUM · design · D12 (decision-record.md:219-222)**
   - **Summary:** the layout check (`bin/node`, `lib/node_modules/npm`, `LICENSE`, root not `/usr`) does not prove an official, self-contained binary.
   - **Counterexample:** a Homebrew-on-Linux keg or an nvm source build (`nvm install -s`) has the same layout under the user's home. Its `node` links against Homebrew or system shared libraries that are never sent. The run goes to the farm and fails there, instead of staying local with the cause the record promises.
   - **Evidence:** decision-record.md:221-223.

9. **MEDIUM · design · D13 (decision-record.md:230)**
   - **Summary:** "entries whose key lies under `node_modules/`", read as a key prefix, drops nested workspace dependencies.
   - **Counterexample:** a workspace hub whose lock holds `packages/a/node_modules/lodash` because of a version conflict. The hub never sends that tarball. `npm ci --offline` on the farm then lacks it, and the install step fails the run. D1 says workspaces run on the farm.
   - **Evidence:** decision-record.md:43, 230-231.

10. **LOW · consistency · D14 (decision-record.md:249-250)**
    - **Summary:** `usageMarker` only stamps a held marker's time for least-recently-used eviction. What keeps trim away from a live run is the slot grant (`python.go:118`), and trim's in-use test covers only running binaries. Marking a dependency is also skipped for dependencies in `missing`.
    - **Counterexample:** the record says marking prevents removal under a run. It does not, so a plan that relies on the marker as the guard has no real guard.
    - **Evidence:** `internal/farmserve/python.go:117-119`, `internal/farmserve/trim.go:157`, `internal/farmserve/language.go:252-266`.

11. **LOW · design · D6 (decision-record.md:126)**
    - **Summary:** only the farm server's old `pythonwheels` directory is removed.
    - **Counterexample:** the hub's old fetch root, the `wheels` directory under the farm directory, keeps every fetched wheel forever once the kind's directory moves to its own subdirectory.
    - **Evidence:** `internal/lymdirs/dirs.go:424-426`, `internal/gatecli/farm.go:378-380`.

12. **LOW · design · D13 (decision-record.md:235-238)**
    - **Summary:** an `https` `resolved` URL on a private registry that needs auth is not covered.
    - **Counterexample:** the hub's fetch gets a 401. The record names no local cause for that case, only for non-registry sources and missing integrity, so the run fails instead of staying local.
    - **Evidence:** decision-record.md:235-238.

13. **LOW · design · D15 (decision-record.md:268-270)**
    - **Summary:** "v0.5.0 to `548bf08` adds no change lym adapts to" covers a commit range, but the pin is v0.6.0, which is tagged after a further round trip.
    - **Counterexample:** any quarry commit between `548bf08` and v0.6.0 is unexamined, so the "no adaptation" claim says nothing about the tag lym will pin.
    - **Evidence:** decision-record.md:268-270; `git ls-remote` shows tags ending at v0.5.0.

**Tool calls**

1. `internal/farmserve/trim.go` in-use and eviction lines, `internal/farmlisten` symlink use, and an untracked-files search: the manifest lacked trim's in-use rule and how toolchain links are sent.
2. `internal/farmserve/language.go:200-250` and the symlink handling in `unpack.go` and `provision.go`: needed to check D12's claim that symlinks travel as uv-python's do.
3. `internal/farmserve/unpack.go:45-100` and `internal/farmserve/scheduler.go:170-200`: needed to check how symlinks are unpacked and when trim runs against held slots.

I created no throwaway repositories.
