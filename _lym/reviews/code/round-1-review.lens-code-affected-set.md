```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I looked at what the diff's changes reach outside the lines it touches.

**Affected set, per change:**

1. **`missingCapabilitySkip` now matches more reasons** (`internal/gatecli/counters.go:92-103`). This changes which skips land in `toolSkips`, which drives these:
   - `farmroute.go`: `skippedTestsRun`, `farmRerunCause`, `failOnCarriedToolSkips`, `runSkippedHere`, `toolSkipLine`. No change needed: they work on the list whatever its contents. `skippedProgram` returns "" for the new reasons, so `failOnCarriedToolSkips` leaves them alone. Covered.
   - `run.go:854,881` and `gatecore/green.go:117`: a pass where one of these skips happens is no longer recorded green. This includes local calls on a host without a systemd user manager, uv CPython or `localhost.` resolution. The generic wording in `gatecli/doc.go:575` and `run.go:692` still holds. Covered.
   - Upkeep path, `docs/gate-farm.md:595-596`, and the stencil `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:9`: both are generic wording and still hold. Covered.
   - Package doc `internal/gatecli/farmdoc.go:356-362`: updated in the diff. Covered.
   - `docs/gate-farm.md:603-607`: this lists the reasons that count as a host-capability skip by name (Landlock, the user bus, tenter's approval store, skipped inside a farm run, tenter does not enforce) and does not list the three new ones. **Not covered.**
   - Tests: the `TestCounters` rows K/L/M added and N as a negative row; the counts are consistent at 14. Covered.
2. **Research study preamble and index entry** (`docs/research/finalize-webster-gate-time.md:8-12`, `docs/research/README.md:293`):
   - PATTERN-research-preamble: the preamble and the index entry change together. Status stays `open` and the index outcome opens with `open;`. The report body is untouched. Under `README.md:28`, an outcome item names its landing commit or slug, and this one names the slug. Covered.
3. **Commit messages and departures:** the single commit `eefeb2399` describes the diff accurately. It carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: no check is loosened, and the decision record asks for a build, not a bug fix. Covered.
4. **Declared PATTERN changes:** none are declared, and the diff does not touch `PATTERN.md`. Nothing to land.
5. **Stencil wording:** the diff changes no stencil. Not applicable.

**Findings:**

- **MEDIUM, class `consistency`**, at `docs/gate-farm.md:605-607`. The user doc lists every skip reason that counts as a missing host capability for the farm's local rerun, but omits the three reasons the diff adds: no systemd user manager, no uv-managed CPython, and a host name that does not resolve on this machine. A reader of the doc would conclude those tests are not rerun on the hub's machine.
  - Evidence: `docs/gate-farm.md:605` reads "A skip counts so when its reason says a program is not on PATH, or names Landlock, the user bus or tenter's approval store.", and lines 606-607 add only "skipped inside a farm run" and "tenter does not enforce". The diff changes `internal/gatecli/counters.go:102-103` and `internal/gatecli/farmdoc.go:359-360` but not this doc.
  - Fix: add a sentence after line 605 naming the three new reasons, matching the `farmdoc.go` wording.

No throwaway repositories were created.

**Tool calls:**
1. grep over `.md` and `.go` for docs and comments describing which skip reasons count. The manifest held no repo-wide doc search for the rule's wording.
2. Read `docs/gate-farm.md:590-615`, `internal/gatecli/doc.go:570-580` and a skip grep of `pattern/PATTERN-gate-farm.md`. These are the doc and package-doc sites the first call found, which the manifest did not cover.
