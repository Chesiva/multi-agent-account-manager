# Multi-Agent Account Manager

A cross-platform AI assistant multi-account isolation, lightweight protocol chat, and group collaboration tool built with **Tauri 2** (English edition forked from [ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager)).

---

## Supported Services

| Service | Status | Highlights |
| --- | --- | --- |
| **Muse · Meta** | Enabled | Isolated sessions, native Noise/Protobuf protocol chat (with media), email detection, quota & extra usage sync |
| **Hark** | Enabled | Isolated sessions, native protocol chat, system browser PKCE OAuth login, daily/monthly quota sync |
| **Cue (`cue.im`)** | Enabled | Native RPC + Socket.IO streaming for direct & group chats, Google OAuth via system browser, credit quota sync |
| **Xiaodou (`doubao.com`)** | Enabled | Pure native protocol chat with SMS / QR / Cookie login and quota sync |
| **External API / CLI** | Direct & Group | OpenAI-compatible APIs (all platforms) and local CLI agents such as Claude Code / Codex (desktop) |

---

## Key Features

- **Native Multi-Account Isolation**: Uses `MULTI_PROFILE` WebViews on Android (with automatic website-theme matching for the top bar), separate `WKWebsiteDataStore` UUIDs on macOS/iOS (17+), and separate WebView2 `UserDataFolder`s on Windows.
- **Native Lightweight Chat**: Switch Muse/Hark accounts to native protocol chat to save memory and avoid webview overhead, or switch back to WebView anytime.
- **Multi-Account Group Collaboration**: Mix web accounts, OpenAI APIs, and local CLI agents in one group with **Parallel**, **Review** (Draft → Cross Review → Final Synthesis), and **A2A Relay** (`@mention` routing) modes, plus shared context and skills.
- **End-to-End Encrypted Sync (`AES-256-GCM`)**:
  - **LAN QR Sync**: Direct peer-to-peer transfer over local Wi-Fi/LAN with camera QR scanning on mobile.
  - **Optional Cloudflare Relay**: Ephemeral 256-bit key in QR/URI only; ciphertext auto-expires in 3 minutes (self-hostable via [`relay-worker/`](relay-worker)).
  - **WebDAV Cloud Sync & `.maam` Backup**: Encrypted incremental merge without deleting existing local accounts.
- **Cookie Import & Proxy Management**: Paste JSON, Netscape `cookies.txt`, or `Cookie:` headers to sign in; configure per-account HTTP/SOCKS5 proxies or sticky proxy pools (desktop/protocol).
- **Auto-Approval & In-App Updates**: Optional safe tool-call auto-approval and SHA-256 verified in-app updates via GitHub Releases.

---

## Download & Install

Get the latest release from [GitHub Releases](https://github.com/Chesiva/multi-agent-account-manager/releases):

| Platform | File | Requirements |
| --- | --- | --- |
| **Android** | `account-manager-android-universal-release.apk` | Universal ABI (Android 7.0+, requires updated Android System WebView with `MULTI_PROFILE`) |
| **macOS** | `account-manager-macos-universal.dmg` | Apple Silicon & Intel (macOS 14.0+) |
| **Windows** | `account-manager-windows-x64-setup.exe` | x64 (Windows 10 / 11 with Edge WebView2) |
| **iOS** | `account-manager-ios-unsigned.ipa` | arm64 unsigned IPA (iOS 17.0+, sideload with AltStore / SideStore / Sideloadly) |

> **Android Note**: Enable *"Install unknown apps"* when installing or updating in-app. If upgrading from an older build signed with a different key, uninstall the previous version first.

---

## Local Development

Requirements: **Node.js 22+**, **Rust 1.85+** (plus Android SDK/NDK 26+ for Android, or Xcode on macOS for iOS).

```bash
npm ci
npm run tauri -- dev
npm run tauri -- build
npm run tauri -- android build --apk
```

---

## Credits & License

- Upstream project: [ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager)
- Protocol & proxy pool references: [qybaihe/botark](https://github.com/qybaihe/botark), [Resinat/Resin](https://github.com/Resinat/Resin)
- Licensed under [Apache-2.0](LICENSE)
