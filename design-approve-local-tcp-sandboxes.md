# Approve local_tcp: allow in the cs, lyt and sbone tents

`approve-local-tcp-sandboxes` · Note · user

The orch set `network.local_tcp: allow` in the `_tenter/grants.yaml` of cs, lyt and sbone and committed it.
A tented start reads the approved file, so run these from a host shell, each showing the diff to approve:

```
env -C /home/knatte/Code/lym-csharp-LYMHUB/_bolt/_tenter TENTER_CONFIG_DIR=/home/knatte/Code/lym-csharp-LYMHUB/_bolt/_tenter lym tenter approve
env -C /home/knatte/Code/lym-test-LYMHUB/_bolt/_tenter TENTER_CONFIG_DIR=/home/knatte/Code/lym-test-LYMHUB/_bolt/_tenter lym tenter approve
env -C /home/knatte/Code/lym-sandbox-onerepo-LYMHUB/_bolt/_tenter TENTER_CONFIG_DIR=/home/knatte/Code/lym-sandbox-onerepo-LYMHUB/_bolt/_tenter lym tenter approve
```

Then tell the orch: it resumes T4 `trial-step3-rer-c9a015-decisions`, which is held until then.
