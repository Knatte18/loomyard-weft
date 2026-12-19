```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims lens, checking the claims the fix added or rewrote against the code at HEAD.

no findings

Calls made:
1. `grep` of `wait.go` and the fixture configs: needed where `Wait` consults output files, to check card 6's finished-run claim.
2. Read `wait.go:1470-1569`: `checkLivenessTick` was not in context.
3. Read `wait.go:820-873`: the startup-window exits were not in context.
4. Read `wait.go:283-499`: the body of `Wait` was not in context.
5. Read `wait.go:1025-1097`: the handling of a tick with no events was not in context.

I created no throwaway repository.
