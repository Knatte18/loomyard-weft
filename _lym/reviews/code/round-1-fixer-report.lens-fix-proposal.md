```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals carried out as proposed, or nearly so (F1–F8).

- **LOW. F5 change (`internal/peercli/verbs.go` `approvedResult`, `doc.go`).** `default_slots` is now omitted when `--slots` is given and the live hubs can't be read, but `docs/gate-farm.md:804` still says `lym peer approve` prints "the slot capacity an approval with no `--slots` takes, as `default_slots`" without that exception. Only `doc.go` got the new sentence. Evidence: the grep hit at `docs/gate-farm.md:804`, and `if capacity &gt; 0 { result["default_slots"] = capacity }` in `verbs.go`.

I found no breaking case for F1, F2, F3, F4, F6, F7 or F8.

Outside this change, not a finding: under a pending or token offer, `--hubs` naming a previously declined hub that the offer doesn't list still records no packages and drops the declined entry. The fix didn't make that worse, and the confirm text shows `none`, which matches what is recorded.

Calls made:
- One `grep` for `default_slots|declined|hardware threads` over `docs`, `pattern` and `README.md`: my context held no doc pages.
