# Pasteport: Implementation Plan

Based on `docs/superpowers/specs/2026-12-09-pasteport-design.md`. Do not start until the design is approved.

## Repo layout

```
pasteport/
  agent/        Rust workspace (agent binary, core crate)
  pwa/          Web client (TypeScript, Vite)
  docs/
```

## Phase 0: Foundations
- [ ] Create GitHub repo, add CI (cargo fmt, clippy, test; pwa lint/build).
- [ ] Cargo workspace: `core` (types, crypto, protocol), `agent` (binary).
- [ ] Define clip data model and wire protocol (JSON over WebSocket).

## Phase 1: Desktop clipboard watcher
- [ ] `ClipboardSource` trait with macOS (changeCount polling), Windows (clipboard listener) and Linux backends via `arboard`.
- [ ] Text first, images second.
- [ ] Skip concealed/password-manager types.
- [ ] Echo-loop prevention (own-write marker + content hash). Unit tests for dedupe.
- Done when: copying on the machine produces a stored clip; setting a clip does not re-emit.

## Phase 2: History store and local server
- [ ] SQLite store with retention limit and size cap.
- [ ] `axum` server: REST (list, post clip) and WebSocket (live updates).
- [ ] HTTPS via local cert (mkcert path documented).
- Done when: `curl` can post a clip and a WebSocket client receives it.

## Phase 3: Pairing and security
- [ ] QR-code pairing with one-time token, per-device keys.
- [ ] Auth middleware on all routes; payload encryption (X25519 + ChaCha20-Poly1305).
- [ ] Threat-model review of token handling and LAN exposure.
- Done when: an unpaired client gets 401 on every route.

## Phase 4: Desktop-to-desktop sync
- [ ] mDNS discovery (`mdns-sd`), peer connection over WebSocket.
- [ ] Last-writer-wins merge with timestamps.
- Done when: copy on macOS appears on Windows within about a second and vice versa.

## Phase 5: PWA
- [ ] Manifest, service worker, installable on Android and iOS.
- [ ] History list, tap-to-copy (with execCommand fallback), paste box, live updates.
- [ ] Android Web Share Target.
- [ ] iOS Shortcut documented in `docs/ios-shortcut.md`.
- Done when: a phone on the LAN can read and send clips via the installed PWA.

## Phase 6: Tray app and packaging
- [ ] Tray/menu-bar UI, pairing QR window, launch at login.
- [ ] macOS signing and notarization notes; Windows installer; Linux AppImage.

## Phase 7: Optional extensions
- [ ] Web Push notifications for new clips.
- [ ] Image support polish, size limits.
- [ ] Off-LAN via Tailscale documentation, or an optional E2EE relay.
- [ ] TV read-only view via QR link.

## Risks
- macOS pasteboard privacy prompts on newer releases: verify early in Phase 1.
- Browser clipboard read limits on iOS: keep tap-to-copy as the main flow.
- LAN HTTPS friction: document the mkcert/Tailscale path clearly.

## Testing
Unit tests for protocol, dedupe and crypto; integration test with two agents on localhost; manual device matrix (macOS, Windows, Android Chrome, iOS Safari).
