---
round: 2
entries:
  - key: card9-failed-walk-asserts-created-jacquard-local
    status: closed
    finding: N1
    reason: "_lym/plan/09-hubreconcile-walk.md:42-45 now has the last step remove the first walk's jacquard.local.yaml before the new tapestry.local.yaml, so the failing walk creates it afresh, and asserts 'the pair has no jacquard.local.yaml file', pinning both restore branches; the plan is untracked, so no fix commit exists to show."
---
