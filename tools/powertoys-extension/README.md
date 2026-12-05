# Syndic PowerToys Command Palette / PowerToys Run Extension (`syndic-ptrun`)

`syndic-ptrun` is a standalone, zero-dependency Rust helper that connects Windows launcher tools (PowerToys Command Palette, PowerToys Run, Flow Launcher, Raycast for Windows) to Syndic's [Local Authenticated API](../../docs/api.md).

## Building

```powershell
cargo build --release --manifest-path tools/powertoys-extension/Cargo.toml
```

## Prerequisites

1. Open **Syndic → Settings → Local automation API** and turn on **Enable local automation API**.
2. Syndic writes `%LOCALAPPDATA%\Syndic\api-token.json` containing the loopback port (`53320`) and a 256-bit Bearer token.

## Usage

### Querying Palette Items

```powershell
syndic-ptrun query ""
syndic-ptrun query "ring"
syndic-ptrun query "https://syndic.dev"
```

Outputs a JSON array of palette commands (`send-clipboard`, `ring`, `camera` `photo`/`scan`, `send-url`, `send-text`, plus recent timeline items).

### Invoking an Action

```powershell
syndic-ptrun invoke ring
syndic-ptrun invoke send-clipboard
syndic-ptrun invoke camera photo
syndic-ptrun invoke camera scan
syndic-ptrun invoke send-url "https://syndic.dev"
syndic-ptrun invoke send-text "Copied from PowerToys"
syndic-ptrun invoke send-file "C:\Users\Alice\Desktop\notes.pdf"
```
