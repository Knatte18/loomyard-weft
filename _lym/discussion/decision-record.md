## Goal

```markdown
## Seen (operator, 2026-12-05)

In time every lym session runs inside Landlock.
The point is the filesystem: an agent reaches, for reading as well as writing, only the folders it is allowed, such as its own repository.
The `closed-area` record has one domain per hub (D1), so every agent of a hub can read every worktree of that hub.

## Decision (operator, 2026-12-05)

Each session gets only the folders its role needs, in a domain nested below the hub's.

## Design

Narrow each session below the hub's domain to the folders its role needs:
its own pair, the Bolt checkout parts it reads, its account directory, and the toolchains.
The design names each folder per role, and how a narrower domain per session sits with D1's one domain per hub.
A hub without an area runs as it does today.

## Probed (area-access-probes, 2026-12-05)

`docs/research/platform/area-access-probes-2026-12.md`, question 5, shows on Neve that a process in a hub-wide domain
can nest a domain granting only its own worktree, with no privilege beyond `no_new_privs`.
It can then neither read nor write a sibling worktree nor list the hub root,
the hub-wide process beside it keeps its access, its children inherit the narrowing, and no later domain widens it.
Not tried: what a session's domain must also grant (the git directory under the prime's `.git`, the account directory,
the Bolt checkout parts it reads, the toolchains, and the module and build caches); the run finds each and names it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - narrowed-session-keeps-write-on-area-temp-root (class design, severity MEDIUM, open in rounds 1, 2)
  - prime-sessions-keep-whole-hub-domain (class design, severity MEDIUM, open in rounds 1, 2)
  - strand-stored-without-wrap-resumes-unnarrowed (class design, severity MEDIUM, open in rounds 1, 2)
  - whole-bolt-checkout-granted-with-write (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
