---
round: 2
entries:
  - key: old-place-listing-denied-inside-closed-area
    status: closed
    finding: F11
    reason: "29e658924 (comments b6ee27dea): OldPlaceTokenFiles in internal/githubclient/credentialdir.go falls back to the fixed names credentials.json and slack.json when listing the old place fails with fs.ErrPermission inside an area (AreaTokenFile set by cmd/lym/main.go InstallAreaToken), so resolveTentCredentials reaches the area token probe; migrateCredentials returns nil on fs.ErrPermission before MkdirAll; doc comments updated; AReadableAreaTokenRefusesTheLaunch now chmods the old place 0o100 and TestCredentialDir_UnreadableOldPlace expects (newDir, nil) and the two fixed-name paths inside an area. Outside an area the listing error is kept, a narrower scope that answers the finding's unverified guessed-name concern."
---
