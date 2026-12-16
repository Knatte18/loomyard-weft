```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix's changes agree with the decisions, criteria and cross-references around them.

1. **MEDIUM: D11, the recorded SSH port against the WSL exception.**
   - The first run "records the SSH port this machine's offers name, unless the peer record names one: 2222 on a farm-user machine and 22 on any other".
   - On a fresh WSL distribution, that first run happens before the farm user exists, so the rule gives 22. The exception rules out only the mode ("records no mode, starts nothing") and never mentions the port.
   - The second run, started by the Windows script, then finds a port in the record and keeps 22. The offer, the peer setup script and the port proxy all take the wrong port.
   - The D11 criterion does not catch this. Its WSL half checks the mode alone.
   - The exception should either record no port or record 2222. The record should also say which port the Windows script printed by that run carries.

2. **MEDIUM: D11 and D15, "once `lym peer start` has run" against a run that "starts nothing".**
   - D11 keeps "`lym machine start` starts the peer service too once `lym peer start` has run". D15 now uses the same condition.
   - On a fresh WSL farm, the first run has run but recorded no mode. Both verbs would therefore start the peer service that the exception held back.
   - The condition should be a recorded serving mode, or the first run having completed.

3. **LOW: D9, the changed SSH port is tied to one script only.**
   - "A script reruns only for … a changed SSH port, which sshd's drop-in holds" gives the peer setup script's reason.
   - D10's logon task and firewall rule also carry the SSH port, so a changed port needs the Windows script too. Neither D9 nor the criterion "or whose SSH port differs from the applied one, names the root step" says that both scripts are meant.

4. **LOW: D11, `--ssh-port` on a machine whose record already names a port.**
   - The sentence puts the flag under "unless the peer record names one", so there the flag appears to do nothing.
   - D9 plans for a changed SSH port, but no decision names the verb that changes it.

5. **LOW: D9's new last step of the Windows script has no criterion.**
   - D9 says "Its last step runs `lym peer start` in the distribution as the operator's user", and D11 relies on that step.
   - The "D9, D10: the rendered Windows script holds…" criterion lists the script's other contents but not this one.

6. **LOW: D10, "the live trial checks it" has no twin under Open risks.**
   - D10 now leaves the logon task's promptless elevation unobserved and hands it to the live trial.
   - The Open risks line on `peer-machines-live-trial` says only that the note describes the token flow and the setup script and needs a revision. It does not list this check, so the trial's owner would not learn of it.

7. **LOW: D18, the glossary line for the peer service.**
   - D8 now has the peer service write the policy from the record. The D18 line still says only that it "finds tailnet peers, exchanges offers and carries releases between linked machines".

I made no further tool calls and created no throwaway repository.
