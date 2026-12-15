```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix set under the lens fix-code-consistency.

**Findings**

1. **LOW** — `launchWithTenter` still reads the tenting switch a second time (`internal/shuttleengine/tenter.go:625-635`).
   - The new `!confined` branch calls `r.tentingSwitchOn()` again. That re-reads the switch after `launchConfined` already read it, which F4 wanted removed.
   - If the switch flips on between the two reads, an unconfined launch on the real account directory takes the "on but no tenter" warning, or under `RequireTenter` the refusal. That is a wrong outcome in one narrow case.
   - `tentingSwitchOn` also logs its "could not be read again" warning on every call, so a failing read now warns twice per launch.
   - The wrap decision itself is now consistent, and all three callers (`tenter.go:560`, `relaunch.go:72`, `open.go:218`) pass `spec.Confined`.

2. **LOW** — the `heldLoginFileName` comment in `internal/shuttleengine/claudeengine/loginrenew.go:63-66` is now stale.
   - It says "A launch records the token the credentials file holds as it starts the session."
   - A confined launch now records the real token from `launched.LoginDir`, not the file the session reads, and drops its expiry.
   - The `recordLaunchLogin` comment is correct; the constant's comment was not updated with it.

**Sets I checked and found complete**
- F1: `recordLaunchLogin` has one production caller (`claudeengine.go:411`) and two test callers, all using the new signature.
- F2/F5: no other `.md` or `.go` file says `lym claude login` runs under tenter. The only other hit is a research note about login printing, which is unrelated.
- F6: no "real credentials" phrasing remains anywhere, and `OpenLaunch` and `Prepare` both carry the new wording.
- F7: `shuttleengine/doc.go:236` and the two `loginreplaced.go` comments agree in past tense. `ErrAgentDiedOnLoginReplaced` is left as the review directed. The assertion at `shedadapters/multillm_test.go:388` matches its text.

**Calls made**
1. A grep of `.md` and `.go` for login-under-tenter and read-only-login phrasing, real credentials, and the changed identifiers. My context did not hold repo-wide search results for these sets.
2. A grep for "stand-in" across the shuttleengine files, to see whether any other comment still describes the held-login record or its expiry. My context did not hold those files. The only hits were descriptions of the stand-in login file, which the fix leaves unchanged.

I created no throwaway repositories.
