```yaml
lens: fix-proposal
outcome: reported
```

I checked the change made as proposed, F2's guarded `gate.build`, by building cases where the guard gives the wrong result.

Finding:

1. **MEDIUM.** Applies to the guard command in D2 and the D17 bullet that carries it.
   - Summary: the guard compares only `package-lock.json` with npm's hidden lock. When `package.json` changes and `package-lock.json` does not, the build skips `npm ci` on this machine but runs it on the farm, so the two places can give different gate verdicts.
   - Case: a change bumps a dependency's version range in `package.json` without updating the lock. On this machine the guard holds, because the lock is not newer than `node_modules/.package-lock.json`. So `npm ci` never runs, `tsc` and vitest run against the old packages, and the call passes. A farm-placed tier gets a fresh tree with no `node_modules`, runs `npm ci`, and fails because npm refuses a `package.json` that is out of sync with the lock. Before the fix, `npm ci` ran on every call, so the mismatch failed on this machine too. The guard brings in a pass that depends on where the tier runs.
   - Evidence: D2's guard is `{ [ -f node_modules/.package-lock.json ] && [ ! package-lock.json -nt node_modules/.package-lock.json ]; } || npm ci ...`. D2 also lists `package.json` among the row's `build_config.base_names`, so `package.json` is a build input. D14 says a farm run's tree never carries `node_modules`.
   - Change: add `&& [ ! package.json -nt node_modules/.package-lock.json ]` to the guard, in D2, the D17 bullet and the D17 review criterion.

I found nothing else wrong with the guard:
- **Operator order:** the shell reads `{…} || npm ci && npx tsc` as `({…} || npm ci) && npx tsc`, so the type check always runs.
- **Lock changed by git:** a checkout or pull that changes the lock makes it newer than the hidden lock, so the build reinstalls.
- **Fresh farm tree:** with no `node_modules`, the first test fails and `npm ci` runs.

No further tool calls. No throwaway repositories created.
