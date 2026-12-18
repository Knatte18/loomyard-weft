# State the rules for changing code once each

The agent texts told every session that changes code the same rules in several places, and the copies had drifted apart.
Each of these rules now stands in one text, which the stencils that need it include.
This carries out jobs 7 to 13 of `docs/research/one-instruction-per-job.md`, with rows 4 to 6 of its first table.

| Rule | Its one text | Texts that include it |
| --- | --- | --- |
| Learning how an external tool behaves | new fragment `loom-fragment-external-tools` | the Burler and merge fixers, the cold gate fixer frame, the Webster verify fork and implementer, the Weaver batch, the darn writer that runs its own tests |
| Never starting a background or detached process | each engine's edit directive | every spawned role's opening stencil, which renders it; the arbiter and conflict texts drop their copies |
| What a code fixer of a failed check does | new fragments `gatefix-fragment-fix-rules` and `gatefix-fragment-commit-rules` | the five `gatefix-body-*` stencils, `webster-body-verify-fix`, `weaver-body-verify-fix` |
| Which failures a fixer leaves | new fragment `gatefix-fragment-what-to-leave` | the fix rules, and the Discussion and plan fixer bodies |
| Where a code fixer runs its commands | new fragment `loom-fragment-worktree-root` | the fix rules and the Webster implementer body |
| Building a plan card, and the batch report's shared fields | new fragments `implementer-fragment-card` and `implementer-fragment-report-fields` | `webster-body-implementer`, `weaver-template-batch` |
| The darn writer's measurement calls, docs and commits | new fragments `darn-fragment-measurements` and `darn-fragment-docs-and-commits` | both darn Step 4 lists, joined by `makeChangeList` |
| What a test command's answers mean | the gate rule in `internal/shellguard` | every session's system prompt; four stencils drop their copies |
| Waiting for lens forks and saving their reports | new fragment `fan-fragment-run` | `twill-directive`, `burler-fix-self-check`, `burler-cluster-fan` |
| The three dispositions of a review finding | new fragment `fan-fragment-dispositions` | `burler-step-fix`, `twill-judge-critical` |
| A twill writer's resume rules after fork0 | new fragment `twill-fragment-writer-fork-resume` | both `twill-writer-fork` parts |
| Waiting on a command until it answers ready | new engine block `await-ready` | the assistant chair, Burler's and the Bouncer's parent-review waits, the Describe reviewer |

The phrase table in `contracts/stencils/jobtexts_test.go` gains a row for each job this change merges,
so a new copy of a telling phrase fails the scan.
The repeated-line list loses every entry the merges emptied, and the rest are lowered to the lines still shared.

Behaviour that changes:

- The shell guard's gate rule now also says that a result for a tree that changed during the run is for the earlier tree,
  and that a line saying a project ran no test means its tests were skipped and the pass covers none of them.
  The settings golden is rendered again.
- `makeChangeList` in `internal/darnengine` reads three stencils, the writer's own test items and the two shared fragments, and joins them in order.
  Item 6 of the Step 4 list now commits a step at the point item 3 names.
- A Weaver batch now takes a card's `**Commit:**` line as its commit subject, and sweeps the worktree for every name a card retires.
- Weaver's verify fixer now follows a decision notice in its context, and is told what to do with a failure its wider check shows that the report does not list.
- Every committing fixer records a PATTERN departure as a `Pattern-Departure:` trailer.
- The Bouncer's parent-review wait gets an hour's timeout, as the other waits do, in place of a timeout above the command's cap.
- `implementer-spec.md` names the two implementer fragments.

## Design decisions

- Row 6 keeps Weaver stricter than Webster, against the study's recommended answer to its decision 2.
  A Weaver batch gate runs only the batch's own packages, and Weaver's Go records an `OK` batch only when every gate passed,
  so a Weaver batch fixes a failure in its packages that an earlier batch caused.
  Letting it report `OK` over such failures would change that Go, which no rule text owns.
  The Weaver prompt now says why its `OK` needs every gate green.
- The detached-process ban moves into the edit directive instead of the new external-tools fragment, since every spawned role renders the directive and a fork inherits it.
  The darn writer whose tests a cold fixer clears keeps its own test-run rules, as the study proposed, and drops only the ban.
- The fan fragments cover only the fork fans.
  An assistant's fanned review runs fresh subagents inside its own turn through the `assist-fan` engine block, so `burler-assist-cluster-fan` keeps its own wording.
- The study proposed one twill writer-fork stencil with a marker for the validator's steps.
  The validator's text differs in five places, so that marker would move instruction text into Go strings, which the scan cannot read.
  The two parts stay, and share their lens-review and resume rules through a fragment.
- The study's single fix-rules fragment for gate fixers became three.
  The rule on which failures to leave has its own fragment, so the Discussion and plan bodies, which change no code, include it without the code rules.
  The working-directory sentence has its own fragment, since the Webster implementer states it too.
  Each sits two include levels deep at most.

## To check by hand

- `contracts/stencils/twill/twill-judge-critical.md`: its dispositions now follow step 5 as a section, so the directive's closing step 6 comes after that section.
  Check that a writer reads the steps in order.
- `contracts/stencils/darn/darn-fragment-make-change.md`: the external-tools fragment ends item 3 there, and the measurement fragment continues the item after it.
  Render the darn writer prompt for a hub whose writer runs its own tests and check that items 3 to 6 read as one list.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
