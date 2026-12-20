# Gate fixer reply

No code changed and nothing was committed: the reported failure is not a code defect.

- **tier5 had no farm that could take it** (the farm on septim ran `lym` build `eb5f9c9c4c5c`, this hub `2ec0afd9e444`): cleared without a change.
  A re-run of `lym gate test --gate darn-write` ran tier5 on `farm:septim` with 36 passed, 0 failed and 1 skipped on the farm, which the gate then ran on this machine.
  I changed nothing on either machine, so the build mismatch can recur until the farm and this hub hold matching releases.
- tier1 carried its earlier pass of the same tree (107 passed, 0 failed), and the vet and guard runs of tier0 passed.
- The gate lints no comments and the report lists no comment finding, so I ran no comment lint.
