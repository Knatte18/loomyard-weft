---
round: 1
focus:
  - "internal/gatecli/green.go, `recordInertCarried` against `covered` in `subtract`: a call of a key that still takes the inert carry writes a whole entry for the current tree. Settle whether a later `--gate finalize` call on that tree can be carried by such an entry, so that it reuses a pass no run took on that tree, and whether the new test row in scopes_integration_test.go exercises that call order."
  - "Every other path by which a `--gate finalize` call can leave a tier unrun or partly run because of a pass of, or a diff against, another tree (green.go, scope.go): settle which of them the amended entry covers, and whether the claims in the `# Inert paths` section of gatecli/doc.go, the comments in green.go and the change description hold against them."
  - "Which gate key Finalize's gate and the landing queue's batch-chain gate pass to `openGreen` in every run kind: verify against the recipes, `landingRowDeps` and the landing queue code, including how the key reaches the call (a `--gate` call or another entry point), and check the change description's list of run kinds and its stated bound."
---

The entry asks that Finalize's gate, which includes the landing queue's batch gate, reuse a pass only on the exact tree.
The diff enforces this at `carriesOverInert` alone,
so round 1 should settle whether that one check is enough and whether the key it compares is the one those gates use.
