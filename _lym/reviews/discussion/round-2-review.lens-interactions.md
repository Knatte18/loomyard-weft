```yaml
lens: interactions
outcome: reported
```

I reviewed the interactions between the record's decisions (the interactions lens). Three findings: one BLOCKING, two MEDIUM.

**Pairs checked:**
- D2 build makes `node_modules` × D10 red-first links it, on a hub whose tiers run on the farm: **broken** (F-A)
- D10 stops the red-first build × the existing `python-checkout` `.venv` link: **broken** (F-A, Python half)
- D2 build × D14 farm install through the build, with the run-preparation cache: held
- D2 build × D14 kept build tree (reuse skips the build): held; the build key is the call id (`farmroute.go:483-489`)
- D2 `run_settings` `{temp}` × the langtable placeholder set: held (`internal/langtable/langtable.go:284`)
- D2 `tool_paths` × D8 drops × D9 Whole on `package.json`: held, through D8's non-source fallback
- D3 counter declarations × D11 vitest results format and refusal of its own `--outputFile`: held
- D3 farm placement facts × D11 JUnit single invocation × D9 narrowed calls: held; more than one invocation stays local, as pytest does
- D3 protocol bump × D13 "wire shape unchanged": held
- D4 seeding by path × D2 plan kind `none` × D15 file-unit glyphs: held
- D5 alphabet scan and exemptions × D15 `alphabetCodes` entry: held
- D6 per-kind directories and `settings` × D14 run-preparation method: held
- D6 neutral held item and trim × D14 `markUsed` on the content file: held
- D8 test-side rule from the reader × D9 suffix test files × D10 checkout text: held
- D10 no `--passWithNoTests` on red-first × D11 × D10 unjudged bounds: **broken** (F-C)
- D12 npm/npx distribution × D14 offline `npx tsc` and `_npx` in the run cache: held
- Added entries (parent, arbiter) × Constraints × D13 × D14 criterion: **broken** (F-B)
- D3 farm criterion (stand-in script) × D12 to D14 ordering: held
- D17 doc bullet × D2 `shared_build` × D10 bounds: held

**F-A: BLOCKING, design, `_lym/discussion/decision-record.md:67-70` and `:218-220` (D2 × D10)**
- **Summary:** On a hub whose tier runs go to the farm, the worktree never gets a local `node_modules`, so red-first fails every time and its way forward sends the user back into the same farm call. The same change takes away Python red-first's only route to a `.venv` when the worktree has none.
- **Evidence for the TypeScript half:**
  - A tier placed on the farm sends `gate.build` as the farm run's first command (`internal/gatecli/farmroute.go:483-489` `farmBuild`, `farmattempt.go:267-269`).
  - The local `runBuild` runs only on the local path and on a local rerun (`farmroute.go:468`, `:612`).
  - So D2's claim at :69 ("Locally it makes the worktree's `node_modules`, which the tiers and D10's red-first link read") is false when tiers run on the farm.
  - D10 checks out the base, which is always local (`farmcore` `BarCheckout`). It then fails with "a gate call whose tier runs the shared build" as the way forward. That call goes to the farm again and still leaves no local `node_modules`.
- **Evidence for the Python half:**
  - Today `linkVirtualEnvironments` skips the link when the worktree has no `.venv` (`internal/gatecli/redfirstpython.go:221-223`).
  - The shared build in the checkout then makes the `.venv`.
  - D10 stops that build (`red_first_shared_build: false`) and states no replacement.
  - Python red-first in such a worktree then runs with no environment. That can read as a collection-error red, a false pass of the red-first check.
- **Fix:** In D10, have red-first run `gate.build` in the worktree, not the checkout, before it links, whenever the linked directory is missing, on both rows. Alternatively, name a local-host gate call as the way forward and state the Python case. Correct D2's sentence to match.

**F-B: MEDIUM, consistency, `_lym/discussion/decision-record.md:394-396` (Constraints) and `:451` (D14 criterion)**
- **Summary:** The record was never updated to match the arbiter's added entry.
- **Evidence:**
  - The entry (:373) orders Constraints to name four facts, each with its fallback and its pinning test.
  - Constraints still names two facts, with no fallback.
  - D13 (:295) skips by `os`/`cpu`/`libc` and states no fallback.
  - The D14 criterion asserts that `npm ci` skips the foreign-platform optional entry. Under fallbacks (2) and (3) that entry is sent, not skipped, so the criterion would pin the opposite of the fallback design.
- **Fix:** Rewrite Constraints with the four facts, each fallback and each pinning test, as the entry says. In D13 and in the D14 criterion, say the skip holds only while fact (2) holds.

**F-C: MEDIUM, design, `_lym/discussion/decision-record.md:233-237` and `:253` (D10 × D11)**
- **Summary:** D10's unjudged bounds rest on vitest writing a JUnit file even when it finds no test file, and nobody has observed that.
- **Evidence:**
  - D11 (:266-269) keeps `--passWithNoTests` off red-first runs.
  - D10 says a vitest root other than the tier's `dir`, or a file that fails to load, "reads unjudged".
  - In those cases vitest's filter may match no test file. The record does not say whether vitest then writes a JUnit file.
  - `support-log.md:43` lists vitest's behaviour on a filter miss as unconfirmed by docs, and the arbiter's four facts do not include it.
  - If vitest writes no file, step 1 fails the run, where D10 promises unjudged.
- **Fix:** Add this as a fifth fact, with its fallback and its pinning recording in D11's criterion. Or state that step 1's failure is the outcome for these bounds, and correct D10's and D17's bound text.

I created no throwaway repository.

**Tool calls:**
1. `languages.yaml` `run_settings`, langtable placeholders and `redfirstpython.go` venv lines: to check D2's `{temp}` and Python's `.venv` link, which the manifest lacked.
2. `redfirstpython.go:205-240` and `build.go` farm references: the `.venv` link's absent-directory path.
3. `runBuild` and `buildsFirst` call sites and `farmattempt.go:255-275`: where the build runs when a tier goes to the farm.
4. `farmroute.go:455-495` and `:600-620`: the local build's ordering against the farm build.
