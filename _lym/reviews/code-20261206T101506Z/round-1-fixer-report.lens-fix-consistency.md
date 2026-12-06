```yaml
lens: fix-consistency
outcome: reported
```

No findings.

I checked each of these against the change set and found nothing stale.
- The `runKeyLints` stderr line, the `lint-comments` `linted` field, `docs/overview.md`, the Lint steps section of `internal/gatecli/doc.go`, and the `internal/gateslot/template.yaml` comment all say the same thing: the comment lint reads only a row with Go's gate extras.
- `cardHint` in `internal/weaverengine/verify.go` now matches the webster `modulePath` seam, which also gives no module path when the config is unreadable.
- The `summary.md` sentences added for F3 and F6 agree with the code and with the `internal/langtable/literalscan_enforcement_test.go` exemption text.

Two small notes, neither reaching LOW:
- The sentence I'd flag in the `internal/gatecli/doc.go` Lint steps section reads "On such a hub a key listing it prints a line saying it read no file." "Such a hub" can be read as the Go-extras hub, which is the opposite of what is meant. It should say "On any other hub".
- The `summary.md` Tests section doesn't list the new `TestConfig_LanguageRowReads` rows.

Tool calls:
1. A grep of docs, Go and YAML files for phrases that still describe the comment lint as reading every hub. I ran it because my context held only the files named in the review, and it returned nothing.

I created no throwaway repositories.
