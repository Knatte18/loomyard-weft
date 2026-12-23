# The farm window on Windows is blank, and closing it can stop the farm

`farm-window-says-nothing` · Task · bug, farm · running · Code-Burler-Review

## Seen

On 2026-12-23 the operator could not tell from Septim's screen whether the farm ran.
The logon task `lym farm logon` opens a console that prints nothing.
The operator may have closed it, and the farm went away about then: Windows still answered, while the connection to WSL was reset.
An earlier window told them that the farm was running.

## Cause

The logon steps in `lymnet/peerengine/windowssetup.go` open the window `lymfarm SSH`, which runs only `sleep infinity`.
It holds WSL up, and closing it can stop WSL and the farm with it. Nothing in the window says so.
The window that shows the farm's runs, `lymfarm watch`, is opened by the Windows setup script alone and not at logon,
so it is gone after a restart of the machine.

## Wanted

- One window on the farm machine, opened at logon, that holds WSL up and shows the farm's state at all times.
- Its first line says in plain words whether the farm is up, and that closing the window stops the farm.
- It shows which machines are connected and what runs for them, as `lym farm watch` does,
  and says plainly when no machine is connected, when nothing runs and when the farm server is not running.
- A failing watch never ends the hold on WSL.
- A machine set up today gets the new window by the setup step `lym peer start` names as lacking.
