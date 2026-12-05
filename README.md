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
- Share your entire screen, an
