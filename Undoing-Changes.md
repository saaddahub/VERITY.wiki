# Undoing Changes

Every change is written to a journal **before** it is made, with the value it replaces. Undo puts that value back. If you or another program changed the setting since, Verity leaves it alone and says so.

Any of these undoes every change:

- **Changes screen:** *Undo everything*.
- **Tray icon:** right-click, *Undo all Verity changes* (works without the main window).
- **Hotkey:** Ctrl+Alt+Shift+V undoes the current game session's changes.
- **Command line** (terminal as administrator):
  ```
  "C:\Program Files\Verity\verity.exe" journal revert-all
  ```
- **Uninstalling** Verity.

Single changes can be undone from the **Changes** screen.

Changes marked as needing a restart also need a restart to be undone.

Before its first lasting change, Verity asks Windows for a System Restore point. If System Restore is off, it tells you and continues only if you agree.
