# Study how one hub can support several languages

`several-languages-research` · Task · research, gate, config, farm · starting · Worktree-Create

## Operator decision (2026-12-25)

A hub should support several languages.
Study how to get there before any of it becomes a task that builds.

## Question

What does it take for one hub to hold several languages, with each change running only the tests it reaches in each language?

## What is known

- Each tier in `gate.tiers` has its own command, `dir`, counter and filter.
- `gate.scoper` names one language for the whole hub, and `gate.build` is one command for the whole hub.
- `language.skills`, `language.rename_tools` and `language.rename_checks` are lists.
- `gate.farm.toolchains` sends the farm the toolchains of further languages; a python entry sends no wheels.
- The note `hub-several-languages` proposes that a tier may name its own scoper and build, and else takes the hub's.
  Judge that proposal against others; it is not decided.

## What to do

1. Find every place that reads `gate.scoper`, or otherwise takes a hub to have one language, and say what each would need.
   Look at least at scope computing, tier choice at each gate key, `gate.build` and shared builds, test counters, test-first checks,
   the refusal of raw test commands and the shell guard, the farm's toolchains and packages, cost baselines,
   the drift records, the code index, unused imports, and what the writers and reviewers are told of the hub's language.
2. Say what a hub of two languages gets today, place by place: works, works with hand-set targets, runs whole, or fails.
   Try it with at most two throwaway repositories under the test helpers' own fixtures or in the sandbox hub `lyt`:
   one of Go and Python, one of C# and Python, with at most three gate calls each.
   Leave `lyt` as it was.
3. Look at how at most three known tools for repositories of several languages choose the tests a change reaches,
   such as Bazel, Nx and Pants, and take only what fits lym.
4. Cover these cases: languages in separate folders, languages mixed in one folder,
   a file two languages share, such as a schema or a test data file, and a change that touches both languages.
5. Compare two or three designs, with what each costs a hub of one language, and recommend one.

## Limits

- Build nothing and change no code of lym.
- The operator has such a hub on OSL46. Never read or log in to that machine, and never read NORCE's code or data.
  List instead the questions to ask the operator about it.

## Report

`docs/research/hub-several-languages.md`: the places found, what works today, the designs compared, the recommendation,
the tasks it would take in order with a size for each, the questions for the operator, and what could not be found out.

Put the decisions the study asks for into the body of the note `hub-several-languages`; file no note of its own for them.
