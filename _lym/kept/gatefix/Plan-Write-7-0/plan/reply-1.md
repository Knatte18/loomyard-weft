# Reply to report-1

## Fixed

- `uses-later-target/2-module-go-mod-guard`: card 2 no longer lists `lymnet/go.mod` under Uses, because cards 4, 8 and 15 target it later.
  The Intent still names the file, and card 2 gains `After: 1-module-and-tier-check`, the card that creates it.
- `doc-go-unlisted/11-state-handed-in`: `internal/testkit/releasekit/doc.go` is now under Edit.
  Uses was rejected because card 14 renames the file later, so Edit is the way forward the report names.
- `doc-go-unlisted/20-farm-provisions-every-module`: `internal/gatecli/doc.go` is now under Uses.
  The doc stays as is, and cards 18 and 19, which also target it, come before card 20.

## Left

- `pattern-headroom` and `pattern-card-headroom/24` and `/25` (blocking): the overview is 28 bytes over the headroom line.
  A fix would change the declared text of the `PATTERN-file-length` and `PATTERN-test-speed` entries,
  or need a `changes` decision on other entries; the parent must record one.
  The writer's own `PATTERN.md` lines on cards 24 and 25 are also unchanged.
- The `create-new-unit` findings are informational and need no fix.
- `lens-review.md` is untouched, and the validator reports no missing or incomplete lens review.
