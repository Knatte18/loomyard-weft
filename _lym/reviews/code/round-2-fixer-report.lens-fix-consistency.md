```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F12 change set (commit `12155d6c8`).

**Findings**

1. **LOW.** Concerns the key names F12 rewrote in the calibration doc's `## The fit`, whose twin in the change description was left bare.
   - Summary: the same refitted `dag` keys still appear by last segment alone in `_lym/landing/summary.md`, so the description and the doc it cites now name them differently.
   - Evidence: the coefficient table at `_lym/landing/summary.md:19-23` lists `` `orientation` ``, `` `message_context` ``, `` `target_messages` ``, `` `test_file_messages` `` and `` `uses_messages` ``. Line 64 reads "The refit sets `test_file_messages` and `uses_messages` to 0."
   - `PATTERN-config-key-names` asks for `<module>.<dotted path>` when naming a config key in a message or doc.
   - If this is changed, `lym loom validate-description` has to run afterwards.

The rest agrees:
- The new `doc.go` sentences match the `dag` comments in `template.yaml` and the calibration doc's fit section.
- The `docs/research/README.md` row and the `estimate.go` field docs name no keys.
- "25k of orientation" at line 33 of the calibration doc is a prose word, not a key name.

Outside the scope of this check: `internal/batcher/doc.go`'s cost-profile paragraph still names `orientation`, `batch_growth` and `write_per_card_line` bare. The branch diff does not show those lines as added.

Tool calls:
1. `git diff` of `estimate.go` and `docs/research/README.md`, plus a grep for bare key names in the research docs and `summary.md`. My context lacked those diffs and the other mentions.
2. Read `_lym/landing/summary.md`. My context held none of it beyond the grep hits.
