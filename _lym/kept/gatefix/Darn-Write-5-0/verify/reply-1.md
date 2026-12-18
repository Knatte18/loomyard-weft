Fixed: `TestStencils_NameGoValues/webster-body-implementer/head_sha:`.
The `head_sha:` report field now stands in the `implementer-fragment-report-fields` stencil, which the implementer body includes,
so the test row checks that stencil, with the same assertion (commit `10cefe94a`).

Left: none.
`lym gate test --gate darn-write` passes; it lints no comments, and the report lists no comment finding.
