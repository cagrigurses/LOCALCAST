# LOCALCAST Architecture

## Scope
A Windows host captures one display/window and optional system audio, encodes media once, and distributes streams to approved browser viewers through individual WebRTC peer connections. This is a target architecture, not a claim of implemented functionality.

## Data flow
```text
Windows Graphics Capture -> frame normalization -> H.264 encoder --+
                                                                    +-> shared encoded stream -> WebRTC fan-out -> browsers
WASAPI loopback ---------> audio normalization -> Opus encoder -----+
Host UI -> session controller -> capture/encoders/server lifecycle
                              -> authorization and device registry
                              -> local statistics
```

## Component boundaries
- **localcast-core:** shared config, IDs, state, metrics, errors and platform-neutral interfaces; no Windows API dependency.
- **localcast-capture:** Windows Graphics Capture, display/window enumeration, timestamps and bounded frame delivery. Drop stale frames rather than accumulating latency.
- **localcast-audio:** WASAPI loopback, device selection, sample conversion, timestamps and device-change handling. Missing audio should visibly degrade to video-only.
- **localcast-media:** normalization and encoder abstractions. Prefer Media Foundation H.264 hardware encoding when available; report software fallback explicitly. Opus for audio.
- **localcast-webrtc:** peer connections, tracks, signaling integration, connection state and per-viewer stats.
- **localcast-server:** Axum viewer/signaling routes, embedded assets, admission, pairing, short-lived grants, rate limits and host APIs. Admin routes stay loopback-only.
- **localcast-desktop (future):** native window/tray controls through a stable session-controller API.

## Lifecycle
```text
Stopped -> Starting -> AwaitingViewers -> Streaming
   ^          |              |              |
   +----------+--------------+----------- Stopping
```
Use explicit state transitions, cancellation, bounded channels and deterministic shutdown. Repeated start/stop must be safe.

## Network model
Select a private LAN interface for viewer/signaling; bind administration to loopback; default port 3131; always show numeric IP fallback; mDNS is optional. No mandatory cloud, public STUN/TURN, external APIs or DNS. Validate WebRTC connectivity on real networks and document limitations.

## Multi-viewer
Capture and encode once. Each viewer gets an independent peer connection and authorization grant. Use bounded per-viewer queues; slow viewers must not stall capture or other viewers.

## Observability
Use typed actionable errors. Keep logs local and redact secrets. Distinguish capture FPS, encoded FPS, send bitrate, dropped frames and transport estimates.

## Packaging
Bundle viewer assets, produce reproducible Windows releases and SHA-256 checksums, and validate native runtime dependencies on a clean Windows 10/11 x64 machine before claiming portability.

## Architecture decisions
For WebRTC, Windows capture bindings, Media Foundation and desktop UI, record alternatives, maintenance/license status, Windows support, risks and rationale. Verify current APIs and build small vertical slices before choosing dependencies.