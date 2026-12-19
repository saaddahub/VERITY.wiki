# Building from Source

## Prerequisites

- Rust stable, target `x86_64-pc-windows-msvc`
- Visual Studio Build Tools 2022 with *Desktop development with C++*
- Node.js and npm, Git

## Build and run

```powershell
git clone https://github.com/saaddahub/VERITY.git
cd VERITY
cargo build --workspace
```

Download the pinned PresentMon build (Verity refuses any binary whose SHA-256 differs):

```powershell
Invoke-WebRequest https://github.com/GameTechDev/PresentMon/releases/download/v2.6.0/PresentMon-2.6.0-x64.exe -OutFile tools\presentmon\PresentMon-2.6.0-x64.exe
```

Install and start the service from an **elevated** terminal:

```powershell
.\target\debug\verity.exe service install --start
```

Run the app:

```powershell
cd apps\verity-ui; npm install; npm run tauri dev
```

## Checks

A change is done only when all of these pass:

```powershell
.\tools\check.ps1          # build, test, generated types, UI tests, clippy, fmt
.\tools\check.ps1 -Admin   # plus admin-only integration tests (elevated)
```

## Release build

```powershell
.\tools\release.ps1
```

- `TAURI_SIGNING_PRIVATE_KEY` (and `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` if set): signs the update and writes `latest.json`. Without it, installed copies cannot update to the build.
- `VERITY_SIGN_THUMBPRINT`: optional code-signing certificate. Without it, SmartScreen warns on install.

Publish the release tagged `v<version>` with the installer, its `.sig` and `latest.json`, since the updater reads `releases/latest/download/latest.json`.
