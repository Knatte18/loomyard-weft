```yaml
lens: walkthrough
outcome: reported
```

Task: run each decision's mechanism end to end on one concrete case and compare the end state with its stated purpose.

**List: decision, case, purpose met**
- **D1:** an orch creates `deploy-lym` with a configured script. The entry gets `A1`, is a draft, and a `done` by hand is refused. Met.
- **D2:** the hub's orch runs `lym config action` once with `--set` and once through the editor. The named guard covers only the first route. Partly met (F6).
- **D3:**
  - `A` depends on `X`, a member of beam `B`; `X` lands into `B`. Not met (F1).
  - `A` starts and waits for the parent lock while a front task is filed. Not met (F2).
- **D4:** `./update-plugins.sh` as the command, with one stray untracked file in the prime. The script fails although steps 3 and 4 passed. Partly met (F4).
- **D5:**
  - `replaces_lym`: the deploy renames the binary, the dobby re-execs, its image then equals the installed file, and the entry becomes `done`. Met.
  - Runner claims after 70 seconds: the dobby has settled `failed`, step 5 sees that and runs nothing. Met.
  - Hub pause in step 2: "not started", empty status, stamps kept. Met.
- **D6:** the operator releases, then an orch changes `depends_on`. The stamp clears and the entry is a draft again. Met.
- **D7:** `peer-join-and-roles` is held and reaches `Finalize`, and a second hold is written while it queues for the lock. It waits, is caught by the second read, and lands once the action is `done`. Met.
- **D8:** a failure of an `operator_release` script gives one relay line and one knock-off without output. Met.
- **D9:** `A` runs and holds `H`; an orch removes or renames `H`. The outcome is undefined (F5). Prune after 7 days: met.
- **D10:**
  - `lym action stop` during step 7: `failed`, but possibly without the caller, or even `done`. Not met (F3).
  - The same verb on another machine of the hub: undefined (F7).
- **D11:** `landing.deploy` runs in a `Land` row after the action has freed the land lock. Met.
- **D12:** glossary lines only, nothing to execute.

**Findings**

**F1. MEDIUM, design.** `decision-record.md:78` (D3; also line 87 and the Goal, line 5)
- **Summary:** An action that waits on a beam's member task starts before that task's code is in the prime.
- **Walk:** `X` lands into beam `B`, so its status is `done`. `metBelow` answers true for any done entry and never looks at its parent. The runner then pulls the prime, whose tip lacks `X`, and the script succeeds. The entry says `done` for a deploy without the code it waited for. The Goal says the entries "have landed", and D3 takes a task's rule over unchanged.
- **Fix:** In D3, say that for an action a dependency on an entry under a beam is met only once the outermost beam above it is done. Say that the cycle check uses the same edge. Add a Tier0 row to the D3 criterion.
- **Evidence:** `internal/boardengine/dependency.go:79-95` (`metBelow`), and `:11` ("A task is done when its status is done").

**F2. MEDIUM, design.** `decision-record.md:102-115` (D4 steps 2 and 5, against D3 lines 77-80)
- **Summary:** D3's start conditions are read once, then step 2 waits without a limit, and only a pause and the run id are read again.
- **Walk:** The dobby starts `A` while landing `L` holds the parent lock. `L` breaks the prime and a front task is filed. The lock goes to the runner, step 5 finds the entry `running` with its run id, and the script deploys the broken prime. D3's rationale calls that "no moment to deploy". An adopt hold that arrives during the wait passes the same way. The record also does not say whether the command and settings come from the start or from step 7, so a script removed or changed meanwhile has no defined result.
- **Fix:** Let step 5 also read again, under both locks, whether a front task is open in the prime and whether an adopt hold stands. If so, end as "not started". State that step 5 reads the script's config, and that a script gone by then fails with D3's reason.
- **Evidence:** `decision-record.md:79`, `:93-94`, `:104`, `:107`, `:114`. The same unlimited poll is in `internal/battenshed/land.go:415-417`.

**F3. MEDIUM, design.** `decision-record.md:146` (D5, against D10 lines 243-244)
- **Summary:** A stopped action can settle from an outcome that the stop itself caused.
- **Walk:** The verb writes the mark and then signals the runner and the script. If the runner handles SIGTERM, or sees the script end before it dies itself, it runs step 8 and records "exit code". D5 says a recorded outcome wins over a stop mark, so the report lacks "stopped by" and the caller. A script that traps SIGTERM and exits 0 with HEAD unmoved is recorded as a success. The entry then becomes `done`, which lifts holds and meets waits. That contradicts D10's bound "it never marks anything done" and its acceptance line 315.
- **Fix:** In D4 step 8, let the runner read the stop mark before it writes an outcome, and record "stopped by" with the caller when a mark stands. In D5, let an outcome win over a mark only when it was recorded before the mark. Add that row to the settling table.
- **Evidence:** `decision-record.md:112`, `:118`, `:146`, `:243-249`. The signal order is from the inherited summary of `internal/runproc/end.go` (SIGTERM, then a 5 s grace); I did not read that file again.

**F4. MEDIUM, design (false premise).** `decision-record.md:278` (Constraints)
- **Summary:** Steps 3 and 4 do not prevent the dirty-tree refusal of `tools/deploy`.
- **Walk:** Step 3 waits for clean tracked files only. `tools/deploy` judges plain `git status --porcelain`, which lists untracked files too. One stray untracked file passes step 3 and fails the script. With a release key the same check runs again after the release gate, so the failure can come after the whole gate has run with landings held.
- **Fix:** Correct the constraint: step 3 prevents the refusal for tracked files only, and an untracked, unignored file still fails the deploy. State this in the worked example of `docs/overview.md`.
- **Evidence:** `tools/deploy/signeddeploy.go:185-190`; `internal/battenshed/land.go:72-73`, `:467-483`.

**F5. LOW, consistency.** `decision-record.md:237` (D9, against D6 line 178 and D7 line 192)
- **Summary:** While an action runs, the effect of removing, merging, renaming or pruning an entry it names is undefined.
- **Walk:** `A` runs and holds `H`, and an orch renames `H`. D7 makes the board rewrite `A.holds`. D9 refuses "any change of" `holds` on a running action. D6 exempts the board's own rewrites from the stamp rule only. One reading blocks the rename or a prune for the whole script; the other lets it through.
- **Fix:** Add to D9 that slugs the board strips or rewrites by itself, as in D6, are not refused on a running action.
- **Evidence:** the three lines cited.

**F6. LOW, design.** `decision-record.md:65-66` (D2)
- **Summary:** The named guard does not cover every write route of the module.
- **Walk:** `refuseAgentTrustedLoginsWrite` compares the keys given by `--set` and `--unset`. An editor save passes no keys, so the guard returns nil, and `refuseHubWrite` lets the hub's orch through. A missing terminal probably stops most agent sessions there, but that is another check than the one D2 names.
- **Fix:** Say that the refusal covers the whole module on every write route, the editor included, and is modelled on that guard. Add an editor row to the D2 criterion.
- **Evidence:** `internal/configcli/configcli.go:563`, `:149`, `:154`, `:613`; `internal/configcli/hubwide.go:155-160` (`refuseAgentTrustedLoginsWrite`), and the comment on `hubWriteRefusal` ("The hub orch's slug-free name and an empty name pass").

**F7. LOW, design.** `decision-record.md:243` (D10)
- **Summary:** `lym action stop` has no defined result on a machine other than the one that runs the script.
- **Walk:** The board is synced, so machine B shows `A` as `running`. The run directory and the processes are on machine A. On B the verb would write a mark that no dobby reads and end nothing.
- **Fix:** Let the verb refuse when the entry's recorded machine is not this one, and name that machine as the place to run it.
- **Evidence:** `decision-record.md:84`, `:135`, `:144`, `:243`.

**Tool calls**
1. Read `decision-record.md`: my context held only a summary of it after compaction.
2. Read `internal/battenshed/land.go`: summarized only, and D4 shares its steps.
3. Read `tools/deploy/signeddeploy.go`: summarized only, and it is the script in the D4 and D5 cases.
4. Listed the functions and guard calls of `configcli.go` and read the first part of `hubwide.go`: the guard's key matching was not in my context.
5. Read the `Pull` seam in `internal/battencli/land.go` and searched for parent lock users: I needed to know whether the pull asks for the parent lock the runner holds. The part I read shows no such request.
6. Read `internal/boardengine/dependency.go`: the exact rule for a beam's member was not in my context.

I created no throwaway repository.
