```yaml
lens: bound-breaker
outcome: reported
```

## Bound-breaker lens report

Claims attacked:

- D2: "`npm ci` reinstalls on every call, the price of a `node_modules` that always matches the lock." **Broken**: two gate calls running at once in one worktree (finding 1).
- D2 bound: a vitest tier without `shared_build` fails on the farm. Held.
- D3: a farm and a hub of different protocols refuse each other as today. Held for wire-shape changes. A layout change outside the wire **can break it** (finding 2).
- D3: existing `counter` and `results` values keep their meaning, so no reinterpretation ships. Held.
- D5 scan bound: Go's constant goes unscanned. Held. The alphabet constants are `glyph.CSharp` and `glyph.Python` (`internal/planglyph/alphabet.go:52-90`), and `resign.go` references neither.
- D6: old `pythonwheels` and hub `wheels` are removed, and wheels are fetched again once. Held for one build. **Broken** across hub and farm builds that share a protocol version (finding 2).
- D9 bound list: what the closure misses. **Broken** by misses it does not list (finding 4).
- D10: "when the worktree holds none, the check fails before it runs." It holds at the start only. `node_modules` can vanish during the run (finding 1).
- D10: with `red_first_shared_build: false`, the checkout runs no build, so `npm ci` never deletes the linked `node_modules`. Held.
- D10: changed `package.json` or lock deps reach the base run through the linked `node_modules`. Held.
- D10 step 2 red: a red from a load failure caused by a missing module is a stated choice. Held as designed.
- D11 `--passWithNoTests` on narrowed calls only. Held.
- D12: `/usr` and `/usr/local` roots stay local, with the official tarball as the way forward. **The way forward misleads** for an official tarball unpacked into `/usr/local` (finding 3).
- D12 bound on shims and Homebrew kegs. Held. fnm's multishell link resolves to its install directory, whose layout matches.
- D13 skip of `link` and `inBundle` entries; the `libc` field missing from older locks. Held. An older lock without `libc` only sends extra musl tarballs.
- D14: a run on a kept tree skips the build and installs nothing. Held. `runsession.run` drops `Commands[0]` on reuse (`internal/farmserve/runsession.go:135-138`). `copyTree` keeps symlinks as they read (`internal/farmserve/buildstore.go:127-133`), so `node_modules/.bin` links survive. The build key is drawn once per gate call (`internal/farmwire/runmessages.go:123`).
- D14: the shared content is only read. Held as a claim pinned by test: the D14 criterion makes the content read-only.
- D14 install-script bound, and Constraint PATTERN-gate-farm (no network on the farm). Held. The farm is loopback-only, so a script that tries to fetch fails.
- Constraints line 394, "Two npm facts". **Contradicts** the arbiter's added entry (finding 5).

### Findings

1. **MEDIUM, design. `_lym/discussion/decision-record.md:67-71` (D2), reaching D10 at `:218-219`.**
   `npm ci` removes `node_modules` and reinstalls it on every gate call.
   - Gate runs join only on the same key. The key hashes the verb, the run directory and the call's words (`internal/gatecli/doc.go:877-880`).
   - So a call with another tier or another scope starts a separate run in the same worktree.
   - Counterexample: a tier1 call's shared build runs `npm ci` while a red-first check's checkout runs vitest through the linked `node_modules`.
   - The red-first test files then fail to load.
   - If vitest records the load failure as a failing testsuite (step 2), the check reads red, so red-first passes falsely.
   - A concurrent vitest tier fails the same way.
   - D10's missing-`node_modules` check runs only before the run starts.
   - Python's build (`uv pip install` over an existing `.venv`, `docs/python-hub.md:53-56`) only adds packages, so Python never had this race.
   - Fix: decide the concurrency. One way is a build that reinstalls only when the lock differs from `node_modules/.package-lock.json`. Another is to state the bound in D2, D10 and D17.

2. **MEDIUM, design. `_lym/discussion/decision-record.md:138-146` (D6), with D3's protocol rule at `:96-97`.**
   D6 moves where both ends keep wheels and drops `UV_FIND_LINKS={root}/pythonwheels/wheels` from the python row (`internal/langtable/languages.yaml:165`), but changes no wire message's shape.
   - `ProtocolVersion` is raised only on a shape change (`internal/farmwire/doc.go:82`, `messages.go:6`).
   - Hello carries the protocol version alone (`internal/farmwire/doc.go:136`). It also carries `BuildID` (`messages.go:52`); whether the hub refuses a farm of another build is unconfirmed.
   - Counterexample if it does not refuse: a hub on the old build sends `UV_FIND_LINKS` pointing at `pythonwheels`, which the new server deleted at start. The offline uv install then fails on the farm instead of being refused.
   - The reverse also breaks: a new hub's runs on an old server get no `UV_FIND_LINKS`, since the old uv-lock `settings` sets none.
   - Fix: D6 raises `farmwire.ProtocolVersion`, or states that the hub refuses a farm server of another build.

3. **LOW, design. `_lym/discussion/decision-record.md:280-281` (D12).**
   A common install unpacks the official tarball into `/usr/local` with `--strip-components=1`. That gives the official layout with root `/usr/local`.
   - D12 keeps the run local with a cause that names an official Node tarball as the way forward, which the hub already uses.
   - Fix: refuse `/usr` and `/usr/local` only when the layout check fails, or have the cause say to unpack the tarball into a directory of its own.

4. **LOW, design. `_lym/discussion/decision-record.md:189-211` (D9).**
   The reader resolves `paths` and `baseUrl` but not other tsconfig resolution options. Its Whole list and its bound list leave them out.
   - `compilerOptions.moduleSuffixes` resolves `./foo` onto `./foo.ios.ts`.
   - `rootDirs` merges directories.
   - A self-reference to the root package's own name through its `exports` reads as a package and adds no edge.
   - Each selects too few tests on a narrowed call, and the stated bounds do not name them.
   - Fix: go Whole when any tsconfig in the tier sets `moduleSuffixes` or `rootDirs`, and when the root `package.json` sets `exports`. Or name these cases in D9's bound.

5. **LOW, consistency. `_lym/discussion/decision-record.md:394-396` (Constraints).**
   Constraints still says "Two npm facts … are pinned by D14's real-npm acceptance test."
   - The arbiter's added entry (`:373`) requires Constraints to name four facts, each with its fallback and its pinning test.
   - The record contradicts the parent's settled decision.
   - Fix: rewrite the bullet with the four facts, fallbacks and tests the added entry lists.

### Tool calls

1. Grepped `internal/gatecli` build code and docs for a per-worktree lock or serialization of gate calls: the manifest did not show whether one worktree's gate calls run at once.
2. Grepped `internal/gatecli/doc.go` for lock rules and `internal/planglyph/alphabet.go` for the alphabet constant names: needed for the D10 race and the D5 scan claim.
3. Read `internal/gatecli/doc.go:876-900` (the key-join rule) and `internal/planglyph/alphabet.go:40-90` (the alphabet constants): these show when separate runs start in one worktree, and the constant names.
4. Grepped gateslot, gatecli and gate docs for a one-gate-call-per-worktree rule: found none.
5. Grepped `internal/farmwire` for the protocol version and build id, and `languages.yaml` for the python `run_settings`: needed for the D6 mixed-build counterexample.

I created no throwaway repository.
