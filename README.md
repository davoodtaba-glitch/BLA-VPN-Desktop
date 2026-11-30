<p align="center">
  <img src="docs/Screenshot.png?v=1311" alt="BLA VPN Desktop" width="420">
</p>

<h1 align="center">BLA VPN</h1>

<p align="center">
  <strong>Windows desktop client</strong> for VLESS / VMess / Trojan / Shadowsocks<br>
  TUN · system proxy · TLS fragment · subscriptions · Wi-Fi hotspot
</p>

<p align="center">
  <a href="https://github.com/davoodtaba-glitch/BLA-VPN-Desktop/releases"><img src="https://img.shields.io/github/v/release/davoodtaba-glitch/BLA-VPN-Desktop?style=flat-square&label=release" alt="release"></a>
  <a href="https://t.me/blavpn"><img src="https://img.shields.io/badge/Telegram-blavpn-26A5E4?style=flat-square" alt="Telegram"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=flat-square" alt="Windows">
</p>

<p align="center">
  <a href="https://github.com/davoodtaba-glitch/BLA-VPN-Desktop/releases/latest"><strong>Download latest release</strong></a>
  ·
  <a href="https://t.me/blavpn">Telegram</a>
</p>

---

## Features

- **TUN** full-system VPN (TAP-Windows) or **Proxy** / **None**
- VLESS, VMess, Trojan, Shadowsocks, REALITY, XHTTP, gRPC
- TLS fragment (anti-DPI) presets + custom packets / length / interval
- **Wi-Fi hotspot** — share the VPN with phones and other devices, leak-free DNS
- Subscriptions with traffic & expiry, import links / JSON
- Live speed wave, session + lifetime totals, public IP & country
- DNS presets (Cloudflare, Google, Quad9, AdGuard, …)
- System tray (green/red icon), run at Windows startup, EN / FA UI
- Connectivity tests (Iran / Google) and in-app GitHub update check

## Requirements

- Windows 10 / 11 (x64)
- **Administrator** for TUN mode (TAP adapter + routes)
- TAP-Windows driver — install from **Settings → Install TAP driver**

## Install

1. Open [Releases](https://github.com/davoodtaba-glitch/BLA-VPN-Desktop/releases/latest)
2. Download the portable zip
3. Extract and run **`BLA VPN.exe`**

No installer required. Settings live next to the exe (`data\`).

## Connection modes

| Mode | What it does |
|------|----------------|
| **TUN** | Full VPN via TAP + tun2socks. Needs admin + TAP driver. |
| **Proxy** | Windows system proxy → local HTTP inbound. No admin. |
| **None** | Local SOCKS/HTTP only — point apps at the ports in Settings. |

## Share the VPN over Wi-Fi (hotspot)

1. Connect with **TUN** mode
2. **Settings → Share VPN (Wi-Fi hotspot) → Start hotspot**
3. Join the Wi‑Fi network from your phone — it rides the VPN automatically
4. The hotspot stops by itself when the VPN disconnects or the app exits

## Quick start

1. **Import** a `vless://` / `vmess://` / `trojan://` / `ss://` link or subscription URL  
2. Pick the config on Home  
3. Choose **TUN** or **Proxy**  
4. Tap the shield to connect  

## What's new

- **1.3.11** — Wi-Fi hotspot: share the TUN VPN with your phone; hotspot DNS is answered by the app's own resolvers (no ISP leak)
- **1.3.9** — internet no longer stays broken after a Windows restart until the VPN is connected once
- **1.3.6** — tray icon turns green when connected, red when disconnected

Full notes in each [release](https://github.com/davoodtaba-glitch/BLA-VPN-Desktop/releases).

## Links

- Releases: https://github.com/davoodtaba-glitch/BLA-VPN-Desktop/releases  
- Telegram: https://t.me/blavpn  

## License

Use at your own risk. You are responsible for complying with local laws.
