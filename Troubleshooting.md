# Troubleshooting

**"…needs Verity run as administrator"**
See [[Administrator Rights]]. Use *Restart as administrator* (0.1.1+) or right-click Verity > *Run as administrator*.

**"Service not installed" or "Service stopped"**
In a terminal as administrator:
```
"C:\Program Files\Verity\verity.exe" setup install
```

**A recording shows no frames**
The game must be in front. Some games in exclusive full screen present through a path PresentMon cannot see; try borderless window.

**SmartScreen warns on install**
Builds are not yet code-signed. Choose *More info > Run anyway* if you downloaded from the official Releases page.

**A second window won't open**
Only one copy runs; launching again focuses the existing window. Check the tray.

**Logs**
`C:\ProgramData\Verity\logs`. They contain process names and paths only, so they are safe to attach to an issue.

**Something still looks changed after uninstalling**
Reinstall Verity and use *Undo everything*; the journal is kept unless you chose to delete app data.

Still stuck? Open an [issue](https://github.com/saaddahub/VERITY/issues) with your Windows version, Verity version, the exact error text and the logs.
