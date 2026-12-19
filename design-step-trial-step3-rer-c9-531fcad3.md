# Operator step for trial-step3-rer-c9a015-decisions, asked in question #9804

`step-trial-step3-rer-c9-531fcad3` · Note · user · done

Agent `ly:trial-step3-rer-c9a015-decisions:darn` of run `trial-step3-rer-c9a015-decisions` asked, in its question #9804, for a step only the operator can take.

The step: `In /home/knatte/Code/lym-csharp-LYMHUB/_bolt/_tenter/grants.yaml set network.local_tcp: allow (line 466), keeping the hub's own additions, then run from a host shell: TENTER_CONFIG_DIR=/home/knatte/Code/lym-csharp-LYMHUB/_bolt/_tenter lym tenter approve`

The question waits on the orch, which answers it once the step is taken.
lym closes this note once the run has moved on; close it sooner with `lym board set-status '{"slug":"step-trial-step3-rer-c9-531fcad3","status":"done"}'`.
