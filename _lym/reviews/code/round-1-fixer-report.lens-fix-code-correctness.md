```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fix's changed code.

no findings

Traced:
- **`accountLaunch`:** an absolute, empty or relative `lymStateHome`, and a failing `areaDir`. Both launching constructors set the field; `NewForWorktree` goes through `NewFromConfig`.
- **`statement`, `wrap`, `withStateHome` and `OpenLaunch`:** the area, unset and plain-directory cases. The state home now reaches only the claude commands, and the pwsh session-wide `WithEnv` form cannot arise, since areas are Linux only.
- **`mkdirPrivateBeneath`:** failures of the mkdir, open and chmod calls. The non-Linux stub matches its signature.
- **Added tests:** the parent's red-check runs show the F1, F2, F3, F4 and F5 assertions failing with their code broken. F8 has no test, and the rubric does not make that a finding here.

I made no further tool calls and created no throwaway repository.
