```yaml
lens: fix-proposal
outcome: reported
```

No findings.

The bullet names the `Language` constant, `farmwire.Languages()` and the four tables. The one extra table, `scoperLanguages`, keys on the scoper name, not on `Language`. The bullet already lists it separately, so it is accurate. The `planparser` switches key on the plan's language, not on farm languages, so they are not part of this seam.

Calls made:
1. `grep` for maps keyed by `Language` and for switches on a language, across `internal` non-test Go files. Context showed only a few tables, so this checked that no keyed table was missing from the bullet.

I created no throwaway repositories.
