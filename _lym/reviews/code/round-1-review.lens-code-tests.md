```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. List each behaviour the diff changes, with the test that would fail if it broke.

Per-behaviour list:
- `cmd/lym/main.go` root `Long` help text: this is static prose that only a human reads. It is exempt, and no test is needed.
- `internal/loomcli/cli.go` `lym loom run` `Long` help text: static prose, exempt. No test asserts it. My earlier grep found no `tmux-free` or `among them` in any loomcli test.
- `docs/overview.md` provider-invariant bullet: static doc prose, exempt.
- `internal/loomcli/roundgate.go` file header comment: a comment with no behaviour, exempt.
- `internal/loomcli/wiring.go` comments at lines 660 and 1294: comments with no behaviour, exempt.
- `internal/shedrecipe/recipe.go` `Env.Landing` doc comment: a comment with no behaviour, exempt.

The diff changes no executable code, no signature, no output key and no file shape. The CLI help strings are human-read output that no other code parses. Under the testing skill's "test what something relies on" rule, they get no test. The diff adds no test and changes none, so there is no redundancy, tautology or loosened check to flag.

Findings: none.

Tool calls: none; my inherited context already held the diff and the earlier grep showing that no test asserts the changed help strings.
