# Pasteport: Design

Date: 2026-12-09
Status: Draft, awaiting owner approval

## Intent

Share clipboard contents across every device on a person's network (Windows, macOS, Linux, Android, iOS, TVs) without relying on a native mobile app, because iOS and Android block background clipboard access.

## Goals

- Desktops (Windows, macOS, Linux) sync automatically in both directions.
- Phones, tablets and TVs use a PWA served by the desktop agent: browse clipboard history, tap to copy, send text back.
- End-to-end private: clipboard data never leaves the user's devices unencrypted.
- Works on the LAN with zero cloud; optional relay later.

## Non-goals

- True background clipboard sync on iOS/Android (not possible with OS rules).
- Native iOS/Android apps in v1.
- Syncing arbitrary files in v1 (text, then images).

## Anti-goals

- Leaking passwords: sensitive copies from password managers must never be stored or synced.
- Open access to anyone on the Wi-Fi: every client must be paired.

## Constraints

- Browser clipboard APIs need HTTPS (secure context) and a user gesture; reading needs foreground.
- iOS Safari has no Web Share Target; iOS uses a Shortcut.
- macOS has no clipboard-change event; poll `NSPasteboard.changeCount`.
- Android 10+ blocks background reads.

## Approaches considered

1. **Native app per platform.** Best UX, but iOS/Android background limits remain and it is five codebases. Rejected.
2. **Desktop agent + PWA (chosen as recommendation).** One Rust agent for desktops, one PWA for everything else. Honest about mobile limits, smallest surface.
3. **Cloud relay first.** Works off-LAN, but adds hosting, cost and a trust problem. Deferred to a later phase.

Owner has not yet formally picked; the chat discussion converged on 2.

## Design

- **Agent (Rust):** clipboard watcher (`arboard`, polling `changeCount` on macOS, native listener on Windows), history store (SQLite), HTTPS + WebSocket server (`axum`), mDNS advertisement (`mdns-sd`), tray UI (Tauri or `tray-icon`), launch at login.
- **Sync protocol:** each clip has id, timestamp, device id, content hash, type. Last-writer-wins; hash plus recorded own-write marker prevent echo loops. Clips tagged with concealed/password-manager types are skipped.
- **Pairing/security:** first pairing via QR code carrying a one-time token; devices then hold a long-lived key. Transport is HTTPS; clip payloads additionally encrypted with a per-pair key (X25519 + ChaCha20-Poly1305).
- **HTTPS on LAN:** mkcert or Tailscale certificates; self-signed fallback with warning.
- **PWA:** installable, service worker for offline shell, history list, tap-to-copy, paste box, Android Web Share Target, optional Web Push.
- **iOS:** documented Shortcut that POSTs shared text to the agent.
- **TV:** open the PWA URL via QR code; read-only is acceptable.

## Left to the builder

Tauri vs plain tray crate, storage schema details, retention limits, image size caps, UI styling.

## Open questions for the owner

1. Primary direction of use: PC to phone, phone to PC, or both?
2. Is off-LAN use needed in v1 (Tailscale) or later?
3. Repo name and visibility (proposed: `pasteport`, private).
