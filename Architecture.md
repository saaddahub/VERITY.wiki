# Architecture

```mermaid
flowchart LR
    subgraph user["User session"]
        UI["Desktop app (Tauri)"]
        CLI["verity CLI"]
    end
    subgraph svc["Verity service (LocalSystem)"]
        IPC["JSON-RPC server"]
        ENG["Capture, Doctor, Actions,<br/>Session Mode, Frame Story, Lab"]
        DB[("SQLite + journal")]
    end
    PM["PresentMon"]
    WIN["Windows counters, ETW,<br/>power, QoS, firewall"]
    UI -- "named pipe" --> IPC
    CLI -- "named pipe" --> IPC
    IPC --> ENG
    ENG --> PM
    ENG --> WIN
    ENG --> DB
```

- **Service.** Runs as LocalSystem and does all privileged work. Takes requests over a named pipe with an explicit DACL, treats every client as untrusted, and runs only actions from its compiled-in catalog with schema-validated parameters. It never runs a client-supplied command line, loads a client-supplied library or writes to a client-supplied path.
- **Elevation check.** The service knows whether each caller is elevated and refuses PC-wide changes from non-elevated callers (see [[Administrator Rights]]).
- **Clients.** The Tauri 2 / React app and the CLI are unprivileged.
- **Frame data.** Intel PresentMon, run as a hash-verified child process, reads system-wide graphics events, so no handle to the game is opened.
- **Storage.** SQLite under `C:\ProgramData\Verity`, frame data compressed with zstd. Timestamps are QPC ticks.
- **Isolation.** All `unsafe` and raw Win32 calls live in `verity-sys`. Other crates reach the OS through traits and are unit-tested with fakes.

## Crates

| Crate / app | Role |
|---|---|
| `verity-core` | Shared types: processes, frames, system info |
| `verity-sys` | Safe Win32 wrappers |
| `verity-actions` | The reversible action catalog |
| `verity-doctor` | Diagnostic rules |
| `verity-session` | Game detection and Session Mode |
| `verity-lab` | Experiment design and statistics |
| `verity-store` | SQLite storage and the journal |
| `verity-storage` | Disk usage and clean-up |
| `apps/verity-service` | The Windows service |
| `apps/verity-cli` | The CLI |
| `apps/verity-ui` | The desktop app |

Specs: [`docs/02-architecture.md`](https://github.com/saaddahub/VERITY/blob/main/docs/02-architecture.md) and the rest of [`docs/`](https://github.com/saaddahub/VERITY/tree/main/docs).
