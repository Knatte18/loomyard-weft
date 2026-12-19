No code fix: the report lists no test or vet failure, and no commit was made.

- Failure: `tier0` could not run, because the farm on septim refused this hub's runs (its build differed from the hub's, and this machine held no verified release).
  It was not a fault in the code.
- Re-run of `lym gate test --gate darn-write`: the first attempt hit the same refusal.
  A later attempt passed: the guard run of `tier0` ran on septim with 208 passed and 0 failed, and `tier1` and the `tier0` vet were carried from earlier passes of this tree.
