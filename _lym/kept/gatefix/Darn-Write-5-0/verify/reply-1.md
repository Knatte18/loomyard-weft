Fixed every failure the report lists: the `internal/langtable` tests that parse the `farmRows` fixture.
The fixture wrote `run_settings` as a flow list holding `{home}`-style placeholders, which YAML refuses inside `[...]`.
It is now a block list with the same entries, as the shipped table writes it.
No assertion changed.

`lym gate test --gate darn-write` passes: tier1 with 1694 passed and 0 failed, and the guard tier0 with 193 passed.
Nothing left unfixed.
