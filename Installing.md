# Installing

## Requirements

- Windows 10 22H2 or Windows 11, x64
- Administrator rights to install. Day-to-day use runs as a standard user; see [[Administrator Rights]].

## Install

1. Download `Verity_<version>_x64-setup.exe` from the [Releases](https://github.com/saaddahub/VERITY/releases) page.
2. Run it and accept the administrator prompt. Until builds are code-signed, Windows SmartScreen shows a warning: choose *More info > Run anyway*.

The installer:

- puts Verity in `C:\Program Files\Verity` (only administrators can change it);
- registers the **Verity service**, which does the work that needs administrator rights (automatic, delayed start);
- keeps data in `C:\ProgramData\Verity`: history, the change journal and logs.

## Update

Install the newer version over the old one, or use the [[Updates]] check in Settings. Your history and journal are kept.

## Uninstall

*Settings > Apps > Installed apps > Verity > Uninstall*. The uninstaller:

1. undoes every change Verity made, through the journal;
2. removes the "Verity game session" power plan if one is left;
3. removes the start-with-Windows entry and the service;
4. deletes the program files.

Tick *Delete the application data* to also remove `C:\ProgramData\Verity`. Otherwise it is kept, so a reinstall still knows what was changed.

If something cannot be undone (for example, the service fails to start), the uninstaller says so and keeps the journal. Reinstall and use *Undo everything*.
