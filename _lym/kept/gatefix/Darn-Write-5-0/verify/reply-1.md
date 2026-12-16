Fixed: `TestDaemon_CrossHubTentedMail/MailToATentedStrandIsDelivered`.

The test process sits in the pane of the receiving hub's alpha.
That alpha is tented in this row, so the receiving daemon now judges the deliver caller tented and checks its pane against the identity records.
The receiving hub's fake held no record.
The row's setup now gives it `placedAs(rcvAlpha)`; no assertion changed.

`lym gate test --gate darn-write ./internal/creelengine` passes (602 passed, 0 failed).
Nothing left unfixed.
