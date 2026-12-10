# LOCALCAST

Local-first wireless screen and system-audio streaming for Windows 10/11.

> **Status:** initial repository bootstrap. Capture, audio, encoding and WebRTC streaming are not implemented yet.

LOCALCAST is an independent implementation inspired by the user-facing capabilities of [Lumen](https://github.com/flaviodelgrosso/lumen); it does not copy its source code or branding.

## Goals
- Capture a selected display or application window.
- Capture system output using WASAPI loopback.
- Encode H.264 video and Opus audio.
- Stream to browsers on the same LAN using WebRTC.
- Require host approval or short-lived pairing.
- Work without cloud, accounts, telemetry or required internet access.
- Eventually ship as a portable Windows x64 executable.

## Planned stack
Rust, Windows Graphics Capture, WASAPI, Media Foundation, H.264, Opus, WebRTC, Axum and an HTML/CSS/JavaScript viewer.

## Layout
See [architecture](docs/ARCHITECTURE.md), [development plan](docs/DEVELOPMENT_PLAN.md), and [security policy](docs/SECURITY.md). Source crates are under `crates/`; browser receiver assets are under `web/viewer/`.

## Build
Requires Rust stable and suitable Windows C++ Build Tools/SDK for native dependencies.

```powershell
cargo check --workspace
cargo test --workspace
```

Build tools are not runtime requirements. The eventual portable application must not download dependencies at launch.

## Security principles
Keep administration loopback-only; expose viewer/signaling only on a selected private LAN interface; never configure UPnP or port forwarding; require viewer authorization; rate-limit pairing; keep logs local and redact secrets. LAN HTTP is for trusted local networks only, never public internet exposure.

## License
No license has been selected. All rights are reserved until a license is added. Review third-party dependency licenses before distribution.