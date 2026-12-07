```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked the record's claims and bounds and built counterexamples where they break.

**Findings**

1. **MEDIUM — D12 (node-dist root rule).**
   - Summary: the "two levels above the resolved `node`" rule accepts a system-wide install and then ships the whole system `bin`.
   - Counterexample: NodeSource's deb puts `/usr/bin/node` beside `/usr/lib/node_modules/npm`. The root resolves to `/usr`, so the check that the root holds `bin/node` and npm's package passes. D12 then says the sent distribution "keeps `bin`", which is all of `/usr/bin`.
   - Debian and Ubuntu's own `nodejs` links the shared `libnode` and `libuv` from `/usr/lib`. If npm is installed under `/usr/lib/node_modules`, that build also passes the check, yet fails on the farm.
   - Fix: require the official tarball's shape, not just `bin/node` plus npm. For example, `bin` holds only `node`, `npm`, `npx` and `corepack`, the root is not `/usr` or `/usr/local`, and the root holds the tarball's top-level files. Otherwise keep the run local with D12's cause.

2. **MEDIUM — D10 (exit-code red rule) against the shared helper and red-first's terminal rule.**
   - Summary: "red when the run exits non-zero" contradicts the helper D10 shares with `python-checkout`. It also turns infrastructure faults into a passing red-first gate.
   - Evidence: `pythonimpact` and `redfirstpython.go` say "A run that judged none of its tests exits 1, as one that wrote no readable JUnit file". `loomshed.NewRedFirstGate` fails such runs terminally, so a run that judged nothing is never red.
   - Counterexample 1: on the base checkout, the hub's `node_modules` is absent. The worktree never ran `npm install`, so the link target is missing, and vitest exits 1 with no JUnit file. D10 calls that red, so a bug fix with a test that never ran passes the gate.
   - Counterexample 2: the same happens when a `vitest.config.ts` imports a module only the diff adds.
   - Counterexample 3: a diff that deletes or renames a test file passes a missing path to vitest, which exits 1 with "No test files found", and that reads as red.
   - D10's bound names only "a crashed worker".
   - Fix: count a non-zero exit as red only when the JUnit file is readable and holds a testcase or file-level error of a changed file. Otherwise the run is unjudged, as python-checkout does. Changed test files the head no longer holds drop out of the targets.

3. **LOW — D9 (`.js`→`.ts` mapping).**
   - Summary: a `.js` specifier that points at a `.tsx` file is missed.
   - Counterexample: `import { C } from './comp.js'` where `comp.tsx` exists. TypeScript's bundler and node16 resolution try `.ts`, then `.tsx`, for a `.js` ending. D9 tries only `.ts`, so the test importing it is not selected, and the narrowed gate misses it.
   - The record's bound does not list this.
   - Fix: a `.js` ending tries `.ts` and `.tsx`, and `.jsx` tries `.tsx`.

4. **LOW — D1 against D9 (npm workspaces).**
   - Summary: D1 says npm workspaces are supported, but D9 runs Whole whenever the root `package.json` sets `workspaces`. On a workspace hub, narrowing never happens.
   - Fix: state the bound in D1 or D17. The doc should say a workspaces hub runs every computed call whole.

5. **LOW — D4 (`none` plan on a Go hub).**
   - Summary: "seeds through the seeder of the hub row's plan kind, and by path when that is `none` too" leaves out the Go hub. Its kind is `go`, which is not `none`, and it has no seeder today.
   - Fix: name the case. A kind without a seeder seeds nothing, as the `go` scope reads cards by package today.

6. **LOW — D6 (old farm wheel directory).**
   - Summary: "goes when the farm's RAM root clears" leaves the old `pythonwheels` directory in tmpfs, outside trim's items, until the farm machine reboots.
   - Fix: farmserve removes the old directory at start, or the record states the RAM cost bound.

7. **LOW — D13 (farm platform names).**
   - Summary: the uv-lock rule names the architecture as Python's `platform_machine` (`x86_64`). npm's `cpu` uses Node's `process.arch` (`x64`, `arm64`). Reusing the rule needs a mapping, which the record does not state.
   - Fix: name it.

**Claims that held**

- D3: a protocol mismatch is refused. `farmlisten` `socket.go`, `relay.go`, `provision.go` and `state.go` compare `farmwire.ProtocolVersion`, so a bump makes the hub and an older farm refuse each other. "No reinterpretation" also holds, since every existing value is kept.
- D5: the exempt set matches the repository. The only non-test files naming quarry's C# or Python constants are `planglyph/alphabet.go`, `planparser/glyphref.go`, `planparser/validate.go` and `batcher/boundary.go`, which D5 moves or keeps.
- D11: the JUnit reader's node is `classname + "." + name`. That gives `file.test.ts.describe &gt; test`, which works for failure naming, and D10 reads `classname` alone, so the per-file judgement holds.
- D14:
  - pacote reads by digest when `!preferOnline &amp;&amp; integrity &amp;&amp; resolved`, which holds offline.
  - cacache's path is hex, split 2/2/rest.
  - Concurrent runs only read the shared cache, since the logs directory is moved to `{temp}` and the update notifier is off.
  - The install step must run before `gate.build`. D14's "before its first command" covers that only if the build step counts as a command, so the plan writer should confirm it.
- D14 bound: esbuild and rollup with `ignore_scripts` work, because their binaries come in platform packages.
- D13 libc: when a lock omits `libc`, the hub fetches the musl variant too. npm installs or skips it consistently, so an offline install still finds what it needs.
- Constraint "the farm shares the hub's architecture": holds per `uvlock.go`'s comment.
- D15: only the alphabet work waits for the tag. The coverage test fails only once a row names `typescript` as its alphabet.

**Tool calls**

- One grep for quarry's C# and Python alphabet constants in non-test Go: context lacked a repository-wide check of D5's exempt set.
- In the same call, a read of `junit.go` `node()`: context lacked how the JUnit node name is formed, for D11 and D10.
- In the same call, a grep for `farmwire.ProtocolVersion` use: context lacked whether a protocol mismatch is refused, for D3.
