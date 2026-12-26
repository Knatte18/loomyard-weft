# Refuse a push whose content holds a secret

`risk-secret-content` · Task · enhancement, fabric · draft

Depends on: [`accepted-risks-on-page`](design-accepted-risks-on-page.md), [`risk-edit-after-vetting`](design-risk-edit-after-vetting.md)

The operator refused this risk on 2026-12-26: it is to be closed, not accepted.

## Seen

The secret check before a push reads file names, never content (`internal/fabriccore/secretpush.go`).
A token or a private key in a file of any other name is pushed, a run's records included, and a records repository may be public.
A raw `git push` passes no secret check at all, and two sessions are exempt from the guard that refuses it:
the orch's, and that of a `lym shuttle run` that an orch or the operator starts.

## Idea

- Read the content of the lines each unpushed commit adds, in the same check, and refuse a push that holds a known form of secret,
  such as a private key block or a GitHub, Slack or Anthropic token.
  Keep to forms that are certain, since a false refusal stops a run.
- The refusal names the commit, the file, the line and the form, and never prints the secret.
- A fixture that only looks like a secret has a way through that the repository records.
- Give the orch and the exempt sessions a way to push that passes the check, or run the check on their raw push too.

The operator does not like git commit hooks, so use none.

`docs/security.md` lists this risk under Open risks: rewrite its item to what is left once this lands.
