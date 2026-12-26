```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposal for F1, which was fixed as proposed, by building a case where it is wrong or breaks something.

no findings

Cases I ran against the new loop, traced from the code and not executed:

- **Late pusher:** a pusher killed at or past the deadline no longer renews it, so a plain process appearing while that pusher is still in `/proc` is killed at once. Before the fix it got up to 10 s. Patience is already spent by then, so this matches the doc comment ("once the running wait is over").
- **Continual new plain processes:** an overdue pid is reported only once no new kills renew the deadline. The old code also postponed the failure this way.
- **Continual new pushers:** the loop stays open while no killed pid is overdue. The old code held open too, by renewing on each late pusher kill. A pusher that outlives 10 s now fails the test.
- **Killed pid gone before its bound:** it drops out of `left` and is never counted as overdue.

No tool calls made, and no throwaway repository created.
