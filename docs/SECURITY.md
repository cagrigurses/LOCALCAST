# LOCALCAST Security Policy

## Trust boundary
LOCALCAST is intended for trusted private LANs, not public internet exposure. No cloud service, telemetry, account or router port forwarding is required.

## Network exposure
- Bind administration to loopback only.
- Bind viewer/signaling only to the selected private LAN interface.
- Do not listen on all interfaces without explicit user selection and warning.
- Never configure UPnP or port forwarding.
- Warn on Windows Public network profiles and explain firewall prompts.
- Provide numeric IP fallback. LAN HTTP has no confidentiality against other devices on the LAN; never expose it publicly. Consider optional locally trusted TLS in a future design decision.

## Authorization
- A URL alone never grants media access.
- Require explicit host approval by default.
- Issue cryptographically random, short-lived, single-use grants after approval.
- Bind grants to pending viewers and consume atomically.
- Expire pending requests and grants; rate-limit attempts.
- Never use predictable IDs as credentials.
- Revocation closes the peer connection and invalidates grants.

## Pairing
A six-digit code is only a convenience. Apply strict attempt limits, expiry and temporary lockout. Never log pairing codes or unnecessarily expose them in URLs.

## Administration
Keep admin routes loopback-only. Use a separate unguessable capability for admin browser actions when required. Protect approve/reject/stop/configuration/disconnect actions.

## Media and privacy
System audio may include calls and notifications. Show a visible sharing indicator and immediate mute/disable control. Do not record unless explicitly enabled in a future feature. Do not collect telemetry or send diagnostics externally. Keep logs local and redact secrets.

## Resource-exhaustion protection
Limit pending/active viewers, bound all queues, drop stale frames, limit request/signaling sizes, apply timeouts and per-client limits. A slow or malicious viewer must not block capture or other viewers.

## Supply chain
Prefer maintained dependencies with clear licenses; review updates and transitive/native dependencies; produce dependency/license inventories; avoid runtime downloads; verify releases with SHA-256.

## Vulnerability reporting
Configure GitHub private vulnerability reporting and add a supported security contact before public release. Do not post exploit details publicly.