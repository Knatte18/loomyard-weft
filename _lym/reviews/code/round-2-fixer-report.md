---
dispositions:
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The proposal checked only the links among the guarded path's own prefixes, which misses a replaceable link inside a link's target; tenter's resolveLinks follows those too. The probe now resolves each path link by link and judges the directory of every link it meets."
---

## What changed

Commits `ecbbd60cf`, `0710392e7` and `d9799b1ca`.

- **F9:** the study's outcome, its README entry, the `shuttleengine` package doc and the `Check` and `probeScript` docs now say that a write grant beneath a guarded directory is not detected.
- **F10, probe:** `probeScript` walks each path component by component.
  It reports a path when a link on the way lies in a writable directory, or when the target is writable.
  The writable test, user-owned chmod branch included, is now the script's `opens` function.
  The proposed prefix-only check was not made, for the reason in the frontmatter.
- **F10, texts:** the refusal in `checkSessionStart` carries the proposed way forward for links.
  It and the sibling comments in `shuttleengine` and `orchengine` now say "write or redirect".
  The change description's probe bullet covers links, and `lym loom validate-description` passes.
- **F10, test:** `linkToForeign` is now expected writable.
  New rows cover a path under a linked directory, a relative path, and on Linux a `/proc` descriptor link, whose directory takes no write, so only its target opens it.

The premise of F10 holds in tenter's `internal/grants/readonly.go`: `ResolveReadOnlyPaths` mounts the resolved target and refuses a link lying in a write-covered directory.

Red checks of `TestConfinement_CheckProbesWrites` (tier 1), each break restored and the tree left clean:

- Without the link-directory test, it failed: `link-foreign` and `link-dir/hosts` were not reported.
  This settles the fact F10 named as unverified.
- Without following a link's target, it failed: the `/proc` descriptor link was not reported.
- Without the relative-path line, it failed on the `open/settings.json` row.

Tier 1 of `internal/tenting`, `internal/shuttleengine` and `internal/orchengine` passed.
The verify gate then failed `TestGofmt_ModuleFilesAreFormatted` on `internal/shuttleengine/tenter.go`:
the refusal's argument list lacked a space.
`d9799b1ca` formats it, and tier 0 of `internal/testkit` and `internal/shuttleengine` passed.

Not pinned by a test:

- Following a dangling link's target, and a replaceable link reached through another link.
  Every directory the test can create counts as writable, so such a row would be reported by its first link anyway.
- The script failing on a link it cannot read.

For the operator: F10 named the operator's own grants as unverified, and I read none.
Under a policy that writes a numbered account's directory, every Claude launch on that account is now refused until the grant is narrowed or the account's links are replaced.

## Self-check

- fix-code-consistency, MEDIUM, the package doc's "each such path" lost its antecedent: fixed.
- fix-code-consistency, LOW, sibling texts still said only "could write": fixed.
- fix-proposal, LOW, the refusal and its doc said only "write": fixed, merged with the line above.
- fix-code-consistency, LOW, a relative guarded path was looked up under `/`: fixed.
- fix-code-correctness, LOW, a failing `readlink` left a link's target unjudged: fixed, the script now fails and the start is refused.

## Disputed

## Deferred

## Rulings
