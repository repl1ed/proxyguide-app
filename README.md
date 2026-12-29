# ProxyGuide

Modern, minimal VPN and proxy client built on **Xray-core** and **Mihomo (MetaCubeX)**.

Official releases, installation guides, and changelogs are published in this repository.

---

## Links

| Resource | Link |
| :--- | :--- |
| **Latest Releases** | [github.com/repl1ed/proxyguide-app/releases](https://github.com/repl1ed/proxyguide-app/releases) |
| **Announcements Channel** | [@ProxyGuide_Community](https://t.me/ProxyGuide_Community) |
| **Community & Support Group** | [@ProxyGuide_Feedback](https://t.me/ProxyGuide_Feedback) |
| **ProxyGuide VPN Service** | [@ProxyGuidebot](https://t.me/ProxyGuidebot) |

---

## Platforms

| Platform | Status | Minimum Version |
| :--- | :--- | :--- |
| **Android** | Available | Android 10 (API 29) |
| **Windows** | Planned | — |
| **macOS** | Planned | — |
| **iOS** | Planned | — |
| **Linux** | Planned | — |

---

## Download (Android)

Download the latest APK from the [Releases](https://github.com/repl1ed/proxyguide-app/releases/latest) page.

| File | Architecture | Recommended For |
| :--- | :--- | :--- |
| `ProxyGuide-v1.0-arm64-v8a.apk` | `arm64-v8a` | Most modern smartphones and tablets (recommended) |
| `ProxyGuide-v1.0-armeabi-v7a.apk` | `armeabi-v7a` | Older 32-bit Android devices |
| `ProxyGuide-v1.0-universal.apk` | `universal` | Both architectures in a single package (larger size) |

### Installation

1. Download the appropriate `.apk` file from the latest release.
2. Open the downloaded file on your Android device and allow installation from this source if prompted.
3. Add a subscription link or node configuration to get started.

---

## Key Features

- **Dual-core engine:** Automatic routing between **Xray-core** (`v26.12.22`) and **Mihomo (MetaCubeX)** depending on protocol and configuration.
- **Broad protocol support:** `VLESS`, `VMess`, `Trojan`, `Shadowsocks`, `Hysteria2`, `TUIC`, `AnyTLS`, `AmneziaWG`, `WireGuard`, `Naive`, `Snell`, `Sudoku`, `Mieru`.
- **Subscriptions & Routing:** Full JSON/YAML subscription parsing, custom routing rules, split tunneling per app, DNS presets, and Geo-assets auto-update.
- **Reliability:** Kill Switch, auto-failover to the fastest working server in the subscription, and transparent in-place core recovery.
- **Interface:** Material 3 Expressive design with Light, Dark, and AMOLED themes, customizable frosted glass blur presets, and two home screen layouts (`Air` and `List` with top or bottom VPN control).
- **Security:** Hardware-backed Android Keystore encryption (`AES-256-GCM`) for local backups and subscription caches.

---

## Verifying Downloads

Each release includes `SHA-256` checksums for every APK file. You can verify a downloaded file before installation:

**Windows (PowerShell):**
```powershell
Get-FileHash ProxyGuide-v1.0-arm64-v8a.apk -Algorithm SHA256
```

**macOS / Linux:**
```bash
sha256sum ProxyGuide-v1.0-arm64-v8a.apk
```

---

## Feedback & Bug Reports

For questions, suggestions, or bug reports, join [@ProxyGuide_Feedback](https://t.me/ProxyGuide_Feedback). When reporting a connection issue, include your app version, Android version, device architecture, and relevant log entries from **Settings → System → Logs**.
