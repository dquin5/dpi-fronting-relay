<h1 align="center">dpi-fronting-relay</h1>

<p align="center">A domain-fronting relay that routes traffic through Google infrastructure to reach sites blocked by DPI-based censorship, with an Android VPN app and a desktop proxy.</p>

<p align="center">
  <a href="https://github.com/dquin5/dpi-fronting-relay/stargazers"><img src="https://img.shields.io/github/stars/dquin5/dpi-fronting-relay?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/dquin5/dpi-fronting-relay/commits"><img src="https://img.shields.io/github/last-commit/dquin5/dpi-fronting-relay" alt="Last commit"></a>
  <a href="https://github.com/dquin5/dpi-fronting-relay/issues"><img src="https://img.shields.io/github/issues/dquin5/dpi-fronting-relay" alt="Open issues"></a>
  <a href="https://github.com/dquin5/dpi-fronting-relay"><img src="https://img.shields.io/github/languages/top/dquin5/dpi-fronting-relay" alt="Top language"></a>
</p>

## Table of contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
  - [Android](#android)
  - [Windows, Linux, or macOS](#windows-linux-or-macos)
  - [Direct mode](#direct-mode)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

This repository contains a relay that helps you reach blocked sites by sending traffic through Google. It ships as an Android VPN app and as a desktop application that runs a local proxy. You can use a config from someone you trust, or set up your own relay with a Google account and either a Cloudflare Worker or a VPS server.

Results depend on your network. A successful connection does not guarantee that every site will load.

Documentation is available in English in this README and in Persian under [docs/fa/guide.md](docs/fa/guide.md).

## What it does

The relay accepts traffic from the Android VPN or the desktop proxy and forwards it through a Google Apps Script endpoint (see [relay/deploy/apps-script/Code.gs](relay/deploy/apps-script/Code.gs)). Cloudflare Worker and VPS deployments are also supported for owners who run their own relay ([relay/deploy/cloudflare/worker.js](relay/deploy/cloudflare/worker.js), [scripts/install-vps-relay.sh](scripts/install-vps-relay.sh)).

- On Android, a VPN service routes selected traffic through the relay.
- On desktop, a local HTTP proxy and a SOCKS5 proxy forward browser traffic through the relay.
- A Direct mode connects to Google services without a relay config.

## Features

| Area | Feature |
|---|---|
| Android | VPN-based connection with Import from Clipboard and manual profile entry |
| Android | Split tunnel settings to choose which apps use the relay |
| Android | Profile export and sharing through the share/export control |
| Desktop | Browser-based setup interface launched with `-gui` |
| Desktop | Local HTTP proxy on `127.0.0.1:8085` and SOCKS5 on `127.0.0.1:1080` |
| Desktop | Built-in CA certificate generation for relay browsing |
| Desktop | Mobile Export for moving a config to Android |
| Relay | Google Apps Script backend, plus Cloudflare Worker and VPS options |
| Modes | Direct mode for Google services, with no relay config required |
| Localization | Persian (`values-fa`) Android strings and Persian documentation |

## Quick start / Installation

**Already have a config?** Download the Android APK from the [Releases page](https://github.com/dquin5/dpi-fronting-relay/releases), copy the config text, open the app, tap **Import from Clipboard**, then tap **Connect**. Allow the VPN prompt the first time.

**No config?** Ask someone you trust for one, or follow [docs/relay-setup.md](docs/relay-setup.md) to set up your own relay. To try Google services without a config, use [Direct mode](#direct-mode).

**Upgrading Android from v2.0?** Export your configs before uninstalling, then install the new build and import them again.

### Choosing a release file

Open the [Releases page](https://github.com/dquin5/dpi-fronting-relay/releases), pick a release, and expand **Assets**.

| Device | File ending |
|---|---|
| Android 9 or newer | `-android.apk` |
| Windows | `-windows-amd64.exe` |
| Linux, Intel/AMD 64-bit | `-linux-amd64` |
| macOS, Apple Silicon | `-darwin-arm64` |
| macOS, Intel | `-darwin-amd64` |

The `-vps.zip` file is for server owners and is not needed to use an existing config. GitHub's **Source code** archives do not contain the applications.

## Usage

### Android

You do not need a computer, a browser proxy, or a CA certificate on Android.

1. Install the Android APK.
2. Copy the complete config text, including the opening `{` and closing `}`.
3. Open the app and tap **Import**. Alternatively, tap **+** and enter the Apps Script URL and app key manually.
4. The imported profile is selected automatically. Tap **Connect** and allow Android's VPN permission.
5. Open a website in your browser to confirm that traffic works. A successful ping alone does not confirm browsing.

To choose which apps use the relay, disconnect first, then change the **Split tunnel** settings.

### Windows, Linux, or macOS

The desktop interface opens in your browser. It controls a local proxy; opening it does not route your browser's traffic automatically.

1. Launch the downloaded file. On Windows, double-click the `.exe`. On Linux or macOS, make it executable and start it with `-gui`:

   ```bash
   chmod +x ./YOUR_DOWNLOADED_FILE
   ./YOUR_DOWNLOADED_FILE -gui
   ```

2. Tap **+** to add a profile. Enter the Apps Script URL and app key, then save and select the profile.
3. Under **Tools → Security**, generate and download the Zyrln CA certificate. Import it into the browser you will use, and enable website trust. In Firefox: **Settings → Privacy & Security → Certificates → View Certificates → Authorities → Import**. In Chrome or Edge, use your operating system's certificate manager to import it as a trusted authority. Only trust a certificate generated by your own installation.
4. In that browser, set the **HTTP proxy** to `127.0.0.1` on port `8085`. In Firefox, also enable the proxy for HTTPS. Chrome and Edge usually follow the operating system proxy settings, which can affect other applications. A SOCKS5 proxy is also available at `127.0.0.1:1080`.
5. Click **Connect**, then load a website in the configured browser.

When you are finished, disconnect and turn off the proxy setting so normal browsing does not point at a stopped proxy.

To move a config to Android, use **Tools → Mobile Export** and transfer the complete text privately.

### Direct mode

Direct mode is intended for Google services. It is not a replacement for a relay for other destinations, and it cannot overcome every network block.

- **Android:** select the Direct/Google entry, tap **Connect**, and allow the VPN permission.
- **Desktop:** select **Direct (Google)**, connect, and set the browser proxy as described above. Direct mode does not need the CA certificate.

## Configuration

A profile is a JSON object. The fields documented for a working profile are:

| Field | Description |
|---|---|
| `url` | The Apps Script deployment URL the relay forwards requests to |
| `key` | The app key, which must match the `AUTH_KEY` value in the Apps Script deployment |

```json
{
  "url": "https://script.google.com/macros/s/EXAMPLE/exec",
  "key": "your-app-key"
}
```

The values above are placeholders. Use only configs from people you trust, and do not paste keys into public issues or logs.

Cloudflare and VPS deployments are described in [docs/cloudflare-setup.md](docs/cloudflare-setup.md) and [docs/relay-setup.md](docs/relay-setup.md). The VPS installer documentation is in [scripts/vps-install/README.txt](scripts/vps-install/README.txt).

## Troubleshooting

| What you see | What to do |
|---|---|
| Config will not import | Copy the whole JSON config and check that it contains `url` and `key`. |
| Unauthorized or wrong key | Ask the config owner to compare the app key with the Apps Script `AUTH_KEY`. |
| Connected, but desktop browsing fails | Recheck the browser proxy and the CA certificate steps. |
| Only some sites fail with Cloudflare | The Cloudflare TCP tunnel cannot connect to Cloudflare IP ranges. Try a VPS profile. |
| Google quota reached | Try a profile from a different Google account or wait for the quota to recover. Deployments on the same account share quota. |
| HTML instead of JSON, or relay unavailable | The relay owner should check Apps Script deployment access, the published version, and quota errors. HTML alone does not prove quota exhaustion. |
| Android asks for VPN permission again | Allow it. Another VPN app may have replaced this one. |

If the problem persists, open an issue at [GitHub Issues](https://github.com/dquin5/dpi-fronting-relay/issues). Include your device, app version, relay backend, the error, and steps to reproduce. Remove keys and private config from logs before sharing them.

## Project structure

```text
.
├── android/              # Android app (Kotlin) and instrumented/unit tests
├── platforms/
│   ├── desktop/          # Desktop entry point, setup, and browser GUI (gui/)
│   └── mobile/           # Mobile bindings and usage tracking
├── relay/
│   ├── appscript/        # Google Apps Script relay client
│   ├── cloudflare/       # Cloudflare Worker deployment (deploy/cloudflare/)
│   ├── exit/             # Exit tunnel service
│   ├── mitm/             # Local proxy and certificate handling
│   ├── netdial/          # Dialing and name resolution
│   ├── route/            # Routing, direct mode, fragmentation, domestic lists
│   ├── tun/              # TUN device engine and TCP/UDP handling
│   └── tunnel/           # Tunnel protocol, client, server, prewarming
├── scripts/              # Build, verification, and VPS install scripts
├── docs/                 # Setup guides (English and fa/ Persian)
├── go.mod                # Go module definition
├── Makefile              # Build helpers
└── LICENSE               # MIT License
```

## Development

Requirements: a recent Go toolchain (see `go.mod`) and, for the Android app, the Gradle wrapper included in `android/`.

Build and test the Go code:

```bash
go build ./platforms/desktop
go test ./...
```

Run the Android unit tests:

```bash
cd android
./gradlew testDebugUnitTest
```

Build helpers and verification scripts live in [Makefile](Makefile) and [scripts/](scripts/). Test notes are kept in [TEST_RESULTS.md](TEST_RESULTS.md) and [EMULATOR_TESTING.md](EMULATOR_TESTING.md).

## Contributing

Contributions are welcome. To get started:

```bash
git clone https://github.com/dquin5/dpi-fronting-relay.git
cd dpi-fronting-relay
go test ./...
```

1. Create a branch for your change.
2. Make the change and run `go test ./...` and, for Android changes, `cd android && ./gradlew testDebugUnitTest`.
3. Open a pull request that describes the change and how you tested it.

Please do not include keys, private configs, or relay URLs in commits, pull requests, or issues.

## License

This project is released under the MIT License. See [LICENSE](LICENSE) for the full text.

## Provenance and credits

This repository mirrors [ajavadinezhad/zyrln](https://github.com/ajavadinezhad/zyrln). The project was originally written by its upstream authors. The commit history in this repository has been re-authored to this owner, [dquin5

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/dquin5/dpi-fronting-relay"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/dquin5/dpi-fronting-relay/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/dquin5/dpi-fronting-relay/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="dquin5/dpi-fronting-relay star, fork and clone history" src="https://opensourceads.com/api/widget/dquin5/dpi-fronting-relay/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/dquin5/dpi-fronting-relay"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/dquin5/dpi-fronting-relay/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/dquin5/dpi-fronting-relay/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="dquin5/dpi-fronting-relay sponsor" src="https://opensourceads.com/api/widget/dquin5/dpi-fronting-relay/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/dquin5/dpi-fronting-relay/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/dquin5/dpi-fronting-relay/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/dquin5/dpi-fronting-relay/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
