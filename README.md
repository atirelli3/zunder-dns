# DNS

Switch DNS: presets and your own named servers

Part of the [zunder](https://github.com/atirelli3/zunder) launcher plugin set used by [archx](https://github.com/atirelli3/archx) — see it listed in [zunder-plugins](https://github.com/atirelli3/zunder-plugins). Vendored into archx by commit + sha256 pin in `tools/vendor/zunder-plugins.txt`.

## Commands

- `dns switch [filter]` — Switch DNS: presets and your own named servers
- `dns add <ip>[#tls-name] <name>` — Add DNS Server (with a name = DNS over TLS)
- `dns info` — everything about the DNS in use (Enter copies a value)
- `dns flush` — Flush the systemd-resolved DNS cache

## Demo

![DNS demo](demo.gif)

## Requirements

Needs the [zunder](https://github.com/atirelli3/zunder) launcher itself. See the plugin's own source for any further runtime dependency.
