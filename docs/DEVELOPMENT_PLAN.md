# LOCALCAST Development Plan

Legend: [ ] not started, [~] in progress, [x] implemented and verified. Initially all implementation tasks are not started.

## Phase 0 — Foundation
- [x] Initial documentation and workspace scaffold.
- [ ] Formatting, lint and test CI.
- [ ] Select project license.
- [ ] Dependency/license audit process.
- [ ] Architecture decision records for capture, WebRTC and UI.

## Phase 1 — Windows capture
- [ ] Enumerate displays and windows.
- [ ] Capture a display and selected window using Windows Graphics Capture.
- [ ] Normalize frames/timestamps; bounded queues and stale-frame dropping.
- [ ] Add capture preview/test harness.
- [ ] Validate monitor changes, locked sessions, minimized windows and elevated-window limitations.
**Exit:** real Windows 10/11 capture without unbounded memory growth.

## Phase 2 — Media encoding
- [ ] Media Foundation H.264 hardware encoder and capability detection.
- [ ] Software fallback.
- [ ] Bitrate, resolution and FPS controls.
- [ ] Keyframes and timestamp handling.
- [ ] Measure latency, CPU and GPU.
**Exit:** valid timestamped H.264 access units and visible active backend.

## Phase 3 — System audio
- [ ] Enumerate render devices and capture WASAPI loopback.
- [ ] Normalize samples and encode Opus.
- [ ] Handle device changes/failures and video-only mode.
- [ ] Synchronize audio/video timestamps.
**Exit:** sustained audio streaming without drift.

## Phase 4 — Single-viewer WebRTC
- [ ] Select maintained Rust WebRTC implementation after API/license review.
- [ ] Local signaling and browser negotiation for H.264/Opus.
- [ ] Embed viewer assets; disconnect/reconnect/shutdown.
- [ ] Validate browsers.
**Exit:** one LAN browser plays live video and optional audio.

## Phase 5 — LAN and authorization
- [ ] Discover private interfaces and bind safely.
- [ ] Keep admin loopback-only.
- [ ] Explicit approval, short-lived single-use grants and optional rate-limited six-digit pairing.
- [ ] QR code, numeric IP fallback and optional mDNS.
- [ ] Firewall and network-isolation tests.
**Exit:** unauthorized clients cannot receive media; approved clients can join on trusted LAN.

## Phase 6 — Multi-viewer
- [ ] Shared capture/encode pipeline and independent peer connections.
- [ ] Bounded queues and slow-client policy.
- [ ] Approval/revocation and stress tests.
**Exit:** adding viewers does not multiply capture/encode work.

## Phase 7 — UI
- [ ] Desktop source/quality/FPS/bitrate/audio controls.
- [ ] Pending/connected viewer list and system/stream metrics.
- [ ] Responsive browser controls and actionable errors.
- [ ] Tray integration after lifecycle is stable.

## Phase 8 — Security and reliability
- [ ] Threat model; test rate limits, replay prevention and grant expiry.
- [ ] Confirm logs contain no secrets.
- [ ] Crash recovery, repeated start/stop, network loss and device-change tests.
- [ ] Profile CPU, memory, encoding and latency; audit dependencies.

## Phase 9 — Portable release
- [ ] Windows x64 executable and bundled assets.
- [ ] Clean-machine runtime verification.
- [ ] Firewall/private-network validation and SHA-256 checksums.
- [ ] Release notes and known limitations.

Compilation alone does not complete OS-specific phases. Record OS build, hardware, browser versions, network topology and real test outcomes.