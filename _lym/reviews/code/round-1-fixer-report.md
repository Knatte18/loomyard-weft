---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The two agent caches were added to the default writable_roots, but ~/.cache/go-build was kept, not replaced: shuttle.tenting is off by default, and an untented Codex session builds with the host cache, so dropping that root would break go there under workspace-write."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1: `internal/shuttleengine/codexengine/template.yaml` lists `~/.cache/go-build`, `~/.cache/lym-agent/go-build` and `~/.cache/lym-agent/go-mod`.
  The expected default and its doc comment in `prepare_test.go` and the writable-root sentence in `docs/overview.md` say the same.
  Red check: with the template's old default restored, `TestLoadConfig_Template` failed on `WritableRoots:[~/.cache/go-build]`.
- F1, from the self-check: `prepareLaunch`, the gate's resume relaunch and `Runner.Open` now make the policy's Go caches before the engine's `Prepare` or `OpenLaunch`,
  through the new `tenting.CreateGoCaches`.
  Codex drops a writable root that does not exist, and the confinement that made the caches was resolved only after that.
  No test was added for this ordering.
- F2: `docs/tenter-network.md` no longer keeps `GOCACHE` or `GOMODCACHE`.
- F3: the header, name and doc comment of the autorun test and the sentence in `docs/overview.md` say "at the worktree's root".
  The comment above the autorun entries in `grants.yaml` says the same.
- F4: the credential test cleans each grant path and matches it against the credential path down to the shorter one's depth, which replaces both the prefix check and the walk up the ancestors.
  Its header, doc comment and the `docs/overview.md` sentence say it judges `~/` grants.
  Red check: with `~/.local/state/lym/*/slack.json`, `~/.local/state/lym/` and `~/.local/*` added to `grants.yaml`, the test failed naming all three; the grants were then removed.
- F5: the `internal/tenting/` line of the package tree names the Go cache creation.

## Self-check

- fix-code-correctness, LOW, the first tented Codex launch on a machine leaves the agent caches out: fixed.
- fix-code-consistency, LOW, the header and overview claim more than the narrowed credential test holds: fixed.
- fix-code-consistency, outside its lens, the same first-launch gap: merged with the correctness finding.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
