# Safety and Privacy

The full binding rules are in [`docs/09-safety.md`](https://github.com/saaddahub/VERITY/blob/main/docs/09-safety.md).

## With games

- Never reads or writes game memory, injects code, hooks, or draws overlays.
- Never changes game files, settings or launch options, and never sends input.
- Installs no kernel driver.
- With anti-cheat detected, runs in strict passive mode and does not open the game process. Verity is designed to stay out of anti-cheat's way, but no third-party tool can guarantee how a vendor treats it.

## With Windows

- Never disables or weakens Defender or any security product, mitigations, memory integrity or UAC.
- Never disables Windows Update, edits boot configuration, changes the paging file, or sets realtime priority.
- Never changes battery power settings.
- Never removes Windows components or apps, and never deletes anything on its own.
- Never restarts the PC.
- Throttles background work; never ends processes.

## No snake oil

Verity refuses tweaks with no measured benefit or known harm: RAM cleaners, disabling the paging file, "debloat" scripts, mass service disabling, registry "GPU priority" keys.

## Your data

Everything stays on this PC. Verity stores process names and paths, counters and frame timings. It never stores window titles, command lines, files you open, network addresses or anything you type.

## Network use

Verity has no telemetry and no accounts. It goes online only for:

- the network test you start, which pings your router;
- the [[Updates]] check, which is off unless you turn it on.
