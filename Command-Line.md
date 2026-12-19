# Command Line

`verity.exe` talks to the same service as the app, for scripting and diagnostics.

```text
verity system info [--json]
verity doctor [--session <id>] [--json]
verity record --pid <pid> | --exe <name> [--duration <seconds>]
verity sessions list | show <id> [--json] | export <id> --csv <path>
verity story show <session> [--json] | export <session> --html <path>
verity games scan | list | add <exe> | remove <id>
verity session status | start --exe <name> | stop | panic | on | off
verity profile show [--game <id>] | set [--game <id>] --file profile.json
verity actions list | plan <id> | apply <id> [--yes] | revert <journal-id>
verity journal list [--open] | revert-all
verity service install | start | stop | uninstall
```

- `verity actions plan <id>` prints the exact change an action would make, and makes none.
- `verity journal revert-all` reverts every change in effect.
- PC-wide changes need an elevated terminal, as in the app.
