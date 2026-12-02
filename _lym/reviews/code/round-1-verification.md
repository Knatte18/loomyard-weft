---
round: 1
entries:
  - key: account-seeding-duplicated-not-in-kit
    status: closed
    finding: F1
    reason: "adcb79739 adds internal/testkit/accountkit.SeedLoggedInAccount, and both battencli testmain_integration_test.go and loomcli smoke_helpers_test.go call it instead of seeding by hand; the kit builds and the three packages vet clean."
  - key: account-names-repeated-literals
    status: closed
    finding: F2
    reason: "adcb79739 and f7de2396b declare AccountDirName and CredentialsFileName once in accountkit, and accountpick_integration_test.go and shuttleparity seats_test.go use them, so no test site keeps the literals."
---
