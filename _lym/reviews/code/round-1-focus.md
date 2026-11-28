---
round: 1
focus:
  - "internal/landingshed/fixerrun.go, fixerRun.run: trace the order of the session end, the remote-tip read, the new TaskHead read and the IsAncestor test, across every end the run can reach (fixed, escalate, dirty, capped, unjudged, session error). Settle whether a moved remote tip is excused or reported correctly on each, and whether a deleted ref or a tip with commits the worktree lacks still ends pushed."
  - "internal/landingshed/fixerrun.go, the run doc comment and the fixerEnd and fixerOutcome comments: settle whether each claim holds on every path, including the claim that a commit the task head holds was judged by the landing gate."
  - "internal/landingshed/fixerrun.go, the TaskHead read moved after the session: settle what a failure there does to the attempt record and the computed outcome, and whether any other reader depended on the head being read before the session."
  - "internal/landingshed/fixerrun_test.go: settle whether the new and changed rows would fail against the old start-head behaviour or a head-equality-only check, as their names claim, and whether a behaviour the diff adds is left uncovered."
  - "contracts/stencils/landing/landing-template-fixer.md: read the rendered fixer prompt, and the other prompts of the landing segment that share the editing passage. Settle whether the push rule is now unambiguous wherever the contradiction the answer key names can arise, and whether 'the editing passage above' points at text that is rendered above it."
  - "Search specs, docs, package comments and stencils outside the diff for statements of the old rule (remote ref excused only against the head the session started from). Settle whether any still states it."
  - "_lym/landing/summary.md: check each claim against the diff, including the Merge danger door and blast radius."
---
The change is small: one condition in the merge fixer run, its halt text, tests, a package comment and one stencil line.
The weight is on whether reading the head after the session keeps the stop for foreign moves, and on whether the prose around it stays true on every path.
