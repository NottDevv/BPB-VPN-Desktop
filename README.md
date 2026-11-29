# NotDev VPN

**A Windows desktop VPN client forked from the BPB VPN project.**

NotDev VPN brings the proxy, tunnelling and deployment capabilities of [BPB VPN](https://github.com/bia-pain-bache/BPB-VPN), an Android-focused project, to Windows through a native desktop interface. It is distributed as a Windows installer and a portable application.

This is an independent Windows fork maintained by NotDev; it is not an official BPB release. Development has focused on adapting the project for Windows, improving reliability, fixing bugs and refining the desktop experience.

> VPN availability, connection quality and privacy depend on your network, server, configuration and local restrictions. No VPN can guarantee anonymity or uninterrupted access.

## Features

- VLESS / Cloudflare Workers connections.
- WARP (WireGuard) and MASQUE support.
- BPB and Aether core integration with separate core selection.
- Alternative WARP/MASQUE registration methods and endpoint discovery.
- Cloudflare and Aether endpoint scanners.
- SSH, Tor, Psiphon and Serverless connection options.
- Tor bridge retrieval, custom bridge management and bridge testing.
- Exit-node selection, proxy chaining and region selection.
- Advanced DNS options: Local DNS, Anti-Sanctions DNS and Fake DNS.
- IPv6, MTU and LAN proxy sharing controls.
- Routing presets for Iran, China and Russia, plus custom bypass, sanction and block rules.
- In-app GeoIP and GeoSite asset updates.
- Browser security features, including WebRTC leak protection and browser privacy guidance.
- Companion browser extensions for Firefox and Microsoft Edge.
- Live upload/download traffic and Worker Request usage statistics.
- Public IP, Cloudflare IP, ping and connection-duration information.
- Windows system-tray integration and in-app release update checking.
- Light/dark/system themes, accent colors and adjustable font size.
- Built-in fonts and support for custom TTF/OTF fonts.
- Settings import, export and sharing.

Availability of individual protocols and options can vary with the selected connection type and bundled core version.

## Geo routing by country

Choose one country in **Settings → Routing → Bypass rules**: Iran (the default), China or Russia. The initial Windows package includes Iran's `geoip.dat` and `geosite.dat` files in its `assets` folder. The app keeps one active pair and automatically selects the appropriate download source for the country you chose when you use **Update Geo**.

- **Iran:** [Chocolate4U/Iran-v2ray-rules](https://github.com/Chocolate4U/Iran-v2ray-rules) — GeoIP and GeoSite.
- **China:** [Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat) — GeoIP and GeoSite.
- **Russia:** GeoIP from [Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat) (for the `geoip:ru` country tag), and GeoSite from [runetfreedom/russia-v2ray-rules-dat](https://github.com/runetfreedom/russia-v2ray-rules-dat) (for Russia-specific domain categories).

**Important:** After changing the selected country, you must run **Update Geo** once before relying on country-based routing. Until the matching files have been downloaded and verified, Geo-based routing rules are held back so the previous country's files are not used by mistake. Your custom domain/IP rules and the independent BitTorrent switch remain separate.

## Download

Get the latest Windows release from the [Releases page](https://github.com/NottDevv/BPB-VPN-Desktop/releases/latest).

- **Setup** — the standard Windows installer.
- **Portable** — the application bundle, which can run without a conventional installation.

## Credits and acknowledgements

NotDev VPN is a Windows desktop fork of [BPB VPN](https://github.com/bia-pain-bache/BPB-VPN). Sincere thanks to the BPB project and its contributors for creating and maintaining the original project and for making this work possible.

Thanks also to the maintainers of the open-source projects and data sources used by this application. Please refer to the licenses and notices shipped with the application for applicable license terms.

For bug reports and feature requests, use the [NotDev VPN issue tracker](https://github.com/NottDevv/BPB-VPN-Desktop/issues).
