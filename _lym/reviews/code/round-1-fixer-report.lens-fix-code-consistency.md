```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the round 1 change set.

**Sets left unchecked:** none. I reran the F7, F8 and F9 searches, and one combined search for F2, F4 and F5. F1, F3 and F6 I checked from context.

**Findings**

1. **LOW: `internal/netstate/doc.go` changed, but its twin in `docs/overview.md:426` did not** (F8).
   The overview still calls it "the running-deploy lock there".
   The fix now says the lock is held only while a signing deploy installs and signs (`netstate/doc.go`: "a production deploy that signs releases is installing and signing").
   F8's premise was that calling it the lock of a running deploy is stale.

2. **LOW: F8 wording is left in the comments of `internal/gatecli/farm_test.go:710-711`.**
   They read "while a deploy here runs to sign it" and "fails past that bound or with no deploy running".
   The sibling comments in `farmchoice.go`, `farmdoc.go` and `farmleaser.go` were reworded to "installs and signs".
   The message at line 750, "with a deploy running %v", uses the same old wording.

`lymnet/farmcore/route.go` still has the old wording too; the review's `## Rejected` section leaves that package to another task.

**Tool calls**
- grep for release-gate texts: my context held only the review's listed F7 sites and an earlier, narrower search.
- grep for deploy-running and deploy-lock wording: no repository-wide F8 search was in my context.
- grep for release-ownership wording: no repository-wide F9 search was in my context.
- grep for the adopt deploy step, stamp fields and "remove the binary" wording: I needed any docs outside the edited files that still describe the old behaviour.
