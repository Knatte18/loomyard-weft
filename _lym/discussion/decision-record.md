## Goal

```markdown
## Paths

Give `divide doc` an `--include` for each of these, and nothing else:

- `PATTERN.md`
- `pattern`
- `tools/sandbox`
- `docs/reference`
- `docs/shared-libs`
- `internal/gatecli`
- `README.md`
- `docs/design`
- `docs/code-comment-conventions.md`
- `docs/dotnet-hub.md`
- `docs/gate-farm.md`
- `docs/getting-started.md`
- `docs/hub-view.md`
- `docs/languages.md`
- `docs/logging-inventory.md`
- `docs/python-hub.md`
- `docs/reed-exploration.md`
- `docs/reed-proposal.md`
- `docs/rust-hub.md`
- `docs/sandbox-howto.md`
- `docs/sandbox-hub.md`
- `docs/skills.md`
- `docs/slack-app.md`
- `docs/typescript-hub.md`

`repo-rewrite-scribe` rewrites `docs/overview.md`, on the other account. Leave out `docs/quarry-holistic-fix-log.md`, which is a record.

## Goal

Rewrite the doc files of these paths to the writing rules of the skills.
It is one of two parts of the doc round; `repo-rewrite-scribe` holds the table of the whole rewrite.
You are the coordinator: leads and workers do the rewriting.

Read `_bolt/_lym/specs/rewrite/rewrite-coordinator-spec.md` in full before anything else; the path starts at the hub, the directory this worktree lies in.
It is your instruction for the rewrite, with the settings and exceptions below.

## Settled with the operator

These settle the spec's section 1. Ask about none of them again.
Send any other question to the orch by creel mail, and go on with the areas it does not hold.

- **Round:** `doc` alone, with the defaults of `divide`: Sonnet.
- **Focus:** this line, word for word, in every worker's prompt, for `PATTERN.md` and `pattern` above all:
  - `A rule keeps its force and its reach: never weaken, widen or drop a "must", "never" or "only", and keep every name, path and ID as it is.`
- **Not every fact has to be kept, and small errors are accepted.** Sonnet rewrites in one shot, and nothing reads the files against the code afterwards.
- **Leads:** six at once, from the first area on after the first few files. Go down to three when an agent meets a rate limit, or the machine has less than 4 GB of memory available.
- **Your own context:** you only organise. Start leads, commit each area, keep the tally and mail the orch.
  Read no doc file, diff or full report yourself.

## The doc round

It is not piloted, and it runs without a stop (operator, 2026-12-24): ask for no approval, and these lines replace section 2 of the spec.

- Rewrite a few files first and commit them.
  One agent checks in their diff that every link, code block, table, heading a link points to, and command is whole, and that no section is lost.
  Put what went wrong right in the prompt for the rest, mail the orch the commit and the findings, and go on at once without an answer.
- Give each later area the same check of its diff, by one agent, before you commit it.
- Restore a file that came out damaged from git and rewrite it once more; leave it as it was when that fails too.
- A file too large for one worker is split into spans of whole sections, one worker per span, one after the other in the same file.
- The orch settles any question that comes up, in the place of the operator, who is asleep.

The scripts of the comment parts are in `loomyard/.scratch/rewrite-kit/` under the hub: copy what fits to this worktree's `.scratch/rewrite/`,
with this worktree's paths in place of `rewrite-part-1`, and take the reviewer out of `lead-prompt.md`.

## Usage limits

When an agent meets a usage limit, start no new agent on that account and mail the orch at once: the operator can lift it.
Never go over to an API key. A block that passed its check is not run again.

## What to report

Mail the orch when the first files are committed, when the round is committed, and on anything that stops the leads.
Give the areas and files, the wall time, the damaged files, any limit error, and the cost at list price by role.
Leave these figures out of the change description.

Take the parent in before the final gate.
When the final gate is green, mail the orch the closing report and end the task without a further word.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-24): Remove the manual sandbox suites in this run

Decision: Remove tools/sandbox, the root sandbox/ launchers, cmd/lym/sandbox_coverage_test.go, docs/sandbox-howto.md and docs/sandbox-hub.md, and every live reference to them: the allowlist rows in cmd/lym/hermeticenv_test.go and tierpurity_test.go, the suite bullet in internal/hardenshed/substrate.go, what internal/lymcwd/enforcement_test.go says of tools/sandbox, docs/getting-started.md, and in docs/overview.md the section 'Sandbox Hub' and its two links alone. Kept: lym harden sandbox with internal/sandboxhub and sandboxcli, the creel.sandbox_hubs key, records under docs/research and docs/benchmarks, and the pattern files with the guards' skip of sandbox/.

Rationale: The operator decided on 2026-12-25 to remove the suites here rather than in a task of its own: no trace of a run of them was found since lym is developed on its own repository, while tasks still keep them up to date and a test demands them.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
