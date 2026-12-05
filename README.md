<div align="center">

<a href="https://www.sendlyshare.com/">
  <img src="https://www.sendlyshare.com/sendly-mark.png" alt="SendlyShare Logo" width="84" />
</a>

# SendlyShare

**Fast, account-free 1 GB file sharing, WebRTC peer-to-peer LAN drop, instant screen share, live notepad & browser-only developer tools.**

[![Live App](https://img.shields.io/badge/Live%20App-sendlyshare.com-2563eb?style=for-the-badge)](https://www.sendlyshare.com/)
[![Max Transfer](https://img.shields.io/badge/Cloud%20Transfer-Up%20to%201%20GB-0ea5e9?style=for-the-badge)](https://www.sendlyshare.com/)
[![LAN P2P](https://img.shields.io/badge/Local%20Drop-WebRTC%20P2P-10b981?style=for-the-badge)](https://www.sendlyshare.com/pairdrop)
[![Zero Logins](https://img.shields.io/badge/Accounts-Zero%20Required-6366f1?style=for-the-badge)](https://www.sendlyshare.com/about)
[![Launched](https://img.shields.io/badge/Launched-March%202026-0f172a?style=for-the-badge)](https://www.sendlyshare.com/about)

[Open Web App](https://www.sendlyshare.com/) • [Local Drop](https://www.sendlyshare.com/pairdrop) • [Screen Share](https://www.sendlyshare.com/screen) • [Live Notepad](https://www.sendlyshare.com/notepad) • [How It Works](https://www.sendlyshare.com/how-it-works) • [About](https://www.sendlyshare.com/about)

<br />

<a href="https://www.sendlyshare.com/">
  <img src="https://www.sendlyshare.com/thumbnail.png" alt="SendlyShare — Fast, Account-Free File Sharing & Privacy Tools" width="760" />
</a>

</div>

---

## Overview

**SendlyShare** (also known as **Sendly**) is an independent, privacy-first web application built to eliminate the friction of everyday cross-device sharing and developer debugging.

Instead of forcing signups, hitting 25 MB email attachment caps, installing desktop software, or pasting sensitive payloads into ad-heavy websites, SendlyShare gives you temporary encrypted file transfers, direct peer-to-peer LAN sharing, real-time collaboration, and local browser utilities in one fast tab.

<div align="center">
  <img src="https://www.sendlyshare.com/images/about-hero.jpg" alt="SendlyShare Cross-Device Sharing & Privacy Tools" width="680" />
</div>

---

## Transfer Modes at a Glance

| Mode | Best For | Transport | Max Size | Retention | Login |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[File Transfer](https://www.sendlyshare.com/)** | Sharing across different networks (PC ↔ Phone / Remote) | HTTPS + Cloudflare R2 | **1 GB** | Auto-expiring temporary window | None |
| **[Local Drop](https://www.sendlyshare.com/pairdrop)** | Instant same-Wi-Fi / LAN transfers with zero server upload | Direct WebRTC DataChannel | Unlimited (device memory) | Never stored on server | None |
| **[Screen Share](https://www.sendlyshare.com/screen)** | Quick remote debugging, demos & walkthroughs | Direct WebRTC DTLS/SRTP | Live stream | Ephemeral session | None |
| **[Live Notepad](https://www.sendlyshare.com/notepad)** | Syncing links, code snippets & notes across devices | Real-time room sync | Text rooms | Temporary room lifecycle | None |

---

## Detailed Feature Breakdown

### 1. Temporary Cloud File Transfer ([sendlyshare.com](https://www.sendlyshare.com/))
- **Up to 1 GB per transfer** with direct presigned uploads and parallel chunked fallback for reliability on slow or restricted networks.
- **6-Digit PIN, Direct Link & QR Code:** Scan with any phone camera or type the 6-digit code to download immediately.
- **Optional Browser-Side AES Lock (up to 50 MB):** Add a password and your browser encrypts the file *before* upload — the password is never sent to or stored on the server.
- **Automatic Expiry:** Links and objects are designed to expire automatically rather than build permanent user archives.

### 2. Local Drop — Peer-to-Peer LAN Sharing ([/pairdrop](https://www.sendlyshare.com/pairdrop))
- **Automatic Local Discovery:** Devices on the same Wi-Fi/network discover each other automatically with friendly device aliases.
- **6-Digit Room Pairing:** Connect devices across different networks using a temporary 6-digit pairing PIN.
- **Zero Server Upload:** File chunks stream directly between browsers over WebRTC DataChannels with flow-control backpressure and instant text messaging.

### 3. Instant Screen Share ([/screen](https://www.sendlyshare.com/screen))
- Share your entire screen, an application window, or a single browser tab via a shareable link.
- Works directly inside modern desktop and mobile browsers — no extensions or desktop clients needed.

### 4. Live Notepad ([/notepad](https://www.sendlyshare.com/notepad))
- Create or join a room instantly to collaborate on text, commands, or quick notes across your laptop and phone in real time.

---

## Browser-Only Developer & Security Utilities

Every utility below executes locally in your browser's JavaScript runtime without uploading your payloads to SendlyShare servers:

| Category | Tool | Key Capabilities | Link |
| :--- | :--- | :--- | :--- |
| **Dev Tools** | **JSON Formatter** | Beautify (2/4-space), validate RFC 8259 syntax with line/column errors & minify JSON | [/json-formatter](https://www.sendlyshare.com/json-formatter) |
| **Dev Tools** | **JSON Cracker** | Render complex nested JSON into an interactive, zoomable node graph with PNG/SVG export | [/json-cracker](https://www.sendlyshare.com/json-cracker) |
| **Dev Tools** | **Diff Checker** | Side-by-side and inline diff comparison for code, configs & plain text | [/diff](https://www.sendlyshare.com/diff) |
| **Dev Tools** | **Web to Text** | Extract clean, structured Markdown from webpages for AI/LLM prompts & reading | [/web-to-text](https://www.sendlyshare.com/web-to-text) |
| **Security** | **JWT Decoder** | Inspect JWT headers, payloads, expiration (`exp`/`iat`) & verify signatures locally | [/jwt](https://www.sendlyshare.com/jwt) |
| **Security** | **Base64 Tool** | Encode & decode UTF-8 text (including Bengali, Hindi & emojis) and URL-safe Base64 | [/base64](https://www.sendlyshare.com/base64) |
| **Security** | **Password Auditor** | Measure Shannon entropy, crack-time estimates & optional k-anonymity breach checks | [/password-auditor](https://www.sendlyshare.com/password-auditor) |
| **Security** | **Link Inspector** | Safely preview suspicious URLs, redirect chains & page metadata | [/link-inspector](https://www.sendlyshare.com/link-inspector) |

---

## Privacy & Security Architecture

- **No Accounts, No Signup Walls:** Every service works immediately without creating an account.
- **Transport & Peer Encryption:** Cloud transfers run over HTTPS/TLS; WebRTC P2P streams (Local Drop & Screen Share) use encrypted DTLS/SRTP channels.
- **Client-Side First:** Optional file password locking (up to 50 MB) and all developer/security tools run locally in your browser.
- **Minimal Technical Logs & Auto-Purge:** Only minimal operational/security metadata is retained on a rolling 30-day window for abuse prevention and reliability — never file contents or passwords.

---

## Supported Platforms

- **Desktop:** Chrome, Edge, Firefox, Brave, Safari (Windows, macOS, Linux)
- **Mobile:** Chrome & Safari on Android and iOS (responsive UI + dark/light theme support)
- **Zero Installation:** Runs 100% in the browser (installable as a PWA if desired)

---

## Resources, Legal & Support

- **Website:** [https://www.sendlyshare.com](https://www.sendlyshare.com/)
- **About & Story:** [https://www.sendlyshare.com/about](https://www.sendlyshare.com/about)
- **How It Works:** [https://www.sendlyshare.com/how-it-works](https://www.sendlyshare.com/how-it-works)
- **Why Use SendlyShare:** [https://www.sendlyshare.com/why-use-sendly](https://www.sendlyshare.com/why-use-sendly)
- **Blog & Technical Guides:** [https://www.sendlyshare.com/blog](https://www.sendlyshare.com/blog)
- **Privacy Policy:** [https://www.sendlyshare.com/privacy-policy](https://www.sendlyshare.com/privacy-policy)
- **Terms of Service:** [https://www.sendlyshare.com/terms-of-service](https://www.sendlyshare.com/terms-of-service)
- **Contact & Support:** [https://www.sendlyshare.com/contact](https://www.sendlyshare.com/contact) (`support@sendlyshare.com`)
- **System Status:** [Uptime Dashboard](https://stats.uptimerobot.com/Vpyi3XzTXh)

---

<div align="center">
  <sub>Built and maintained by <a href="https://github.com/saikatsutradhar">Saikat Sutradhar</a> • Independent Web App</sub>
</div>
