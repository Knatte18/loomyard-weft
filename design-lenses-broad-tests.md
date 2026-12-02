# Review lenses stop asking for a test row per branch

`lenses-broad-tests` · Note · enhancement, lenses

Follow-up of tests-broad-not-every-corner, which rewrote the test patterns and review rubrics to ask for few broad tests, a test of its own only for a case that broke before or guards something critical.

The lens library in internal/lenses/template.yaml still asks per case: the `coverage` lens says "A branch no planned row reaches is a finding", the `code-tests` lens makes every behaviour with no test row a finding, and `test-gaps` and `guard-reach` lean the same way. internal/lenses/config_test.go pins the coverage and code-tests sentences, so the change touches Go and was left out of that text-only task.

Rewrite those lenses to the rubrics new rule and update the pinned sentences in config_test.go.