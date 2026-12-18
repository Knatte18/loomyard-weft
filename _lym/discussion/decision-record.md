## Goal

```markdown
## Seen

`internal/testkit/lymbin` costs 20 processes and 12 git calls on Septim's farm and 8 and 0 on Neve, on every branch.
Its tests build `./cmd/lym` three times.
On Septim each build stamps VCS info and runs git about four times, and costkit counts each git start as a process too.
The package baseline in `_bolt/.lym/gate/package-baselines.json` was recorded on Neve,
so every farm run of the package fails its budget; tmuxkit-closure-cut raised the baseline on 2026-12-18 to get past it.

## Idea

Make a package's cost the same on every host:
build the test binaries of lym with `-buildvcs=false` (or the same VCS setting on every host),
so a farm run counts what a local run counts.
Then lower the raised baseline back to the counts a farm run and a local run share.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-18): No test seam: VCS stamping shows only where the module root is a git checkout

Decision: The fix passes -buildvcs=false in lymbin's go build of ./cmd/lym; the regression guard is the assertion that the built binary's build info holds no vcs setting, which bites on hosts that stamp, such as the farm. No red-first proof on Neve is required.

Rationale: Neve's red-first run on the merge base showed no vcs stamping, since the tree there is not one go stamps from; lymbin always builds from the module root the test binary's working directory gives, so a red-first test would need a copy of the whole module in a repository per test, which costs more than the fix guards.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
