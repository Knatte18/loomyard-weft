```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the round-2 changes agree with the parts of the decision record and support log they touch (fix-consistency lens).

Changed text checked: D2's install-guard paragraph, D10's missing-`node_modules` paragraph and its Python `.venv` paragraph, D17's `docs/typescript-hub.md` bullet and new `docs/python-hub.md` bullet, the Constraints npm-facts bullet, the D10 and D14 acceptance criteria, the D17 review criterion and the support log's Round 2 entry.

Findings:

1. LOW — D10, the sentence left as it was: "Python red-first stops running its build, which makes that doc's claim true".
   The new paragraph after it says Python red-first does run `gate.build` in the worktree when the root holds no `.venv`. The new D17 bullet also changes `docs/python-hub.md`'s Red-first section for this.
   So the earlier sentence now overstates the case: the claim "red-first runs no build" becomes true only for the checkout.
   Evidence: D10 "a row whose field is false runs no shared build in the checkout … which makes that doc's claim true" against the added "when the root holds none, the check runs `gate.build` once on this machine in the worktree before it links".

2. LOW — D17's `docs/typescript-hub.md` bullet: "its bound that a lock change fails the vitest tiers of a gate call already running".
   D2's bound names two effects: the tiers fail, and red-first can pass falsely. The D17 bullet carries only the first, though review F2 asked for the bound in D17 too.
   Evidence: D2 "its vitest tiers fail, and a red-first test file that then fails to load reads red by D10 step 2, so its red-first check passes falsely".

3. LOW — D10's helper paragraph, left as it was: "The checkout, link, per-tier run and JUnit judgement shared with `python-checkout` move to one neutral helper".
   Both kinds now share a new step: build in the worktree when the linked directory is missing, then link. The helper's list doesn't name it, so a plan writer could build it twice, once per kind.
   Evidence: the new D10 paragraphs give the same rule for `node_modules` and for the root `.venv`.

Every other sibling I checked agrees with the change:
- D14's farm install still runs `npm ci` on a fresh tree, because a fresh tree has no hidden lock.
- The PATTERN-gate-farm constraint still holds.
- The D14 criterion now pins the hidden lock that the Constraints bullet names.
- The D10 criteria cover the build-failure, missing-directory and Python cases.

I made no tool calls and created no throwaway repository.
