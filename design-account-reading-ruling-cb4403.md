# Decision for account-reading-self-taken: Choice (b): TestUsageEndpoint_Contract decodes each registered account's real credentials file and fails when claudeAiOauth.accessToken is not a non-empty string or claudeAiOauth.expiresAt is not a JSON number, skipping only when no account holds the file; loginWithToken's doc comment says its file takes the shape that test checks.

`account-reading-ruling-cb4403` · Note · enhancement

The arbiter of run account-reading-self-taken ruled finding F2 of round 3 at Code-Bouncer on its own call, and closed the review segment on the ruling.

Ruling: Choice (b): TestUsageEndpoint_Contract decodes each registered account's real credentials file and fails when claudeAiOauth.accessToken is not a non-empty string or claudeAiOauth.expiresAt is not a JSON number, skipping only when no account holds the file; loginWithToken's doc comment says its file takes the shape that test checks.

Follow-up, which the run does not wait on: The check runs only in the tier3 contract test, which the operator runs by hand, so a drift in the credentials file's shape shows at the next such run.
