## Goal

```markdown
The trial of the gate farm on Septim, which only the operator can start (D21 of the farm's design).
The operator started it on 2026-12-02.
Sleep and wake are out of the trial (operator, 2026-12-02): the operator shuts Septim and its listener down when the farm is not in use.

It measures:

- The pairing from a fresh base distro, including that `sha256sum` is present in it.
  Since `farm-pair-bootstrap` landed, one pasted `lym gate farm pair` command pairs a fresh distro: the start script fetches `lymfarm` by digest over the LAN and checks it.
  The trial runs that paste on the real Windows and WSL2 pair, the desktop shortcut, the fetch across the LAN and the "Press a key to close this window." wait, which its tests did not run.
- The start probes on a Septim set up as D19 says.
- Two concurrent runs, with their peak memory beside a full RAM root.
- Verdict parity with Neve on one tree.
- A listing of what changed on WSL2's disk across a run.
- Whether `/mnt/wslg` is still mounted once `guiApplications=false` is set.
- A comparison of a real `apt-get update` and install run as root, a held-lock answer included, with their recordings.
- Name resolution of the caller from inside WSL2.
- The listener lock probe on Windows.

## Access (2026-12-02)

Neve reaches Septim's WSL2 as root with `ssh -p 2222 root@septim.lan`, through a NAT port proxy the operator's `neve-tilgang.cmd` sets up at every logon.
WSL2 stays up through a minimized Windows window titled "Neve SSH"; closing it ends the access.
Septim must keep NAT networking: mirrored networking is ruled out because it makes the farm very slow (operator).
The run uses that SSH access for every step inside WSL2.
Every step that needs Windows or the operator's hands (the paste into a fresh distro's Windows console, the desktop shortcut, the "Press a key" wait, the Windows listener lock probe)
goes to the parent as one question listing the exact steps, and the parent asks the operator.

## Cap

- One pairing from a fresh distro.
- One start-probe pass.
- One pair of concurrent runs of `lym gate test --upto 2` on one tree, measured once.
- One verdict-parity comparison: the same tree's `lym gate test --upto 2` on Neve and on the farm, once each.
- One `apt-get update` plus one install as root, and one held-lock answer.
- The disk listing, the `/mnt/wslg` check and the name-resolution check, once each.

The report goes to `docs/research/` and lands as the run's commit.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-02): Septim takes one script; everything else goes over SSH

Decision: On Septim the operator runs one script, neve-tilgang.cmd, which exposes WSL's sshd on port 2222; it is already run. Every other step goes from Neve over `ssh -p 2222 root@septim.lan`: put lymfarm into the WSL distro (scp or a fetch run over SSH), pair it, and start it in WSL so it dials Neve's listener. Drop the Windows-hands items: the paste into a fresh distro's Windows console, the desktop shortcut, the 'Press a key' wait and the Windows listener lock probe. Ask the parent nothing for Windows. Where today's lym has no verb for a step over SSH, run that step by hand over SSH and write in the report what lym would need to do it itself.

Rationale: Operator decision (2026-12-02): the least possible setup on Septim, one script that exposes SSH, and a machine with lym does absolutely everything else.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
