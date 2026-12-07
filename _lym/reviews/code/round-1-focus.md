---
round: 1
focus:
  - "internal/gatecli/redfirsttypescript.go and junit.go: does the verdict follow D10's four steps in order, including a failing testsuite with no testcase, classnames joined to the tier's dir (root and nested dir), and the two distinct unjudged causes (vitest root mismatch, no testcase of a selected file)?"
  - "internal/gatecli/redfirstcheckout.go: does the worktree build run on this machine in the worktree, only when the root holds no node_modules or .venv, before the link, with the build's failure and the still-missing directory each failing under the cause and way forward D10 names? Can the link, the working-tree copy or the checkout cleanup write into or delete from the worktree?"
  - "internal/gatecli/redfirstpython.go against its text at the review base: did moving to the shared helper keep Python's node-id selection, .venv linking beyond the root, collection-error-counts-red judgement and unjudged cases?"
  - "buildsFirst and its callers (build.go, tiers.go, redfirst.go): is red_first_shared_build read only for red-first checkout runs, so ordinary tier runs still build, the dotnet row keeps its build, and Python and TypeScript run none in the checkout?"
  - "Test-side rule: does the helper take it from each language's import reader (typescriptimpact/reader.go for test, tests and __tests__ directories; Python's conftest.py and dir_suffixes), and which changed files keep working-tree text, including deleted or renamed ones?"
  - "internal/gateslot (tiers.go, template.yaml), the plan overview stencil, the darn write template, recipe comment and loomshed comment: do they meet D7 with no fixed language list or stale red-first claim, does the new language line in the rendered tier lists reach every consumer of that rendering correctly, and was any stencil rule dropped or weakened?"
  - "docs/typescript-hub.md, languages.md, python-hub.md, gate-farm.md: do they cover each item of D17, and do their config examples, commands and behaviour claims match the code (key names, row values, farm install and install-script bound)?"
  - "Tests the diff adds or changes: do they cover D10's acceptance criteria, is any assertion at the review base loosened or removed (redfirstpython_integration_test.go, test_integration_test.go), and are JUnit fixtures real recordings rather than hand-written stand-ins?"
---

Seed focus drawn from the decision record, the commit messages and the diff's file list; no code has been judged.
