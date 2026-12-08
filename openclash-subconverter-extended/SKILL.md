---
name: openclash-subconverter-extended
description: Set up, tune, and troubleshoot OpenClash, Mihomo, SubConverter-Extended, and AdGuard Home on OpenWrt/Kwrt (including single-arm bypass gateways). Use for subscription conversion, empty or 403 Providers, official IPK upgrades, DNS/Fake-IP leak and cache troubleshooting, three-layer ad-blocking and HTTPDNS/DoT anti-bypass hardening, multi-provider quota routing, and TLS EOF or Cloudflare 403 proxy diagnostics.
---

# OpenClash + SubConverter-Extended

Use this skill to make a router's subscription conversion reproducible and to distinguish conversion failures from Provider download failures. Preserve the user's chosen OpenClash configuration and subscription sources.

## Route the work

1. Inspect the router's architecture, firmware, **actual package database**, free storage, existing OpenClash configuration, and any running converter. An `apk` executable alone does not mean the firmware is APK-managed.
2. For installation or upgrades, read [installation.md](references/installation.md). Prefer the matching official IPK on opkg firmware or APK on APK firmware. For an official IPK upgrade, read [official-ipk-upgrade.md](references/official-ipk-upgrade.md), which covers configuration restoration and the narrowly verified Kwrt translation dependency exception. The v1.9.7 repack is a historical fallback; never initialize a second APK database merely to install this service.
3. For OpenClash setup, multiple subscriptions, or empty nodes, read [openclash.md](references/openclash.md). Configure the backend and verify both the generated YAML and each Mihomo Provider separately.
4. For an existing OpenClash and AdGuard Home DNS path, `dnsmasq` leak audits (`noresolv`/`allservers`), NAS-vs-router AdGuard placement, direct-client cutovers with local DNS rewrites, layered ad-blocking, false-positive whitelisting, or deciding whether to add MosDNS, read [dns-adguard.md](references/dns-adguard.md). Verify generated forwarding config and trace test queries through the normal client entry point.
5. For single-arm bypass-gateway kernel/firewall tuning, `openclash_custom_overwrite.sh` multi-provider quota routing, Quick Start config rebuilds, or diagnosing client reconnects (`tls handshake eof`, Cloudflare `403`, stale Fake-IPs), read [bypass-gateway-proxy-ops.md](references/bypass-gateway-proxy-ops.md).
6. Before changing a live router, capture timestamped remote and local backups plus a rollback path. Validate shell/Ruby syntax (`sh -n`, `ruby -c`) before restarting OpenClash. After updating OpenClash, allow time for the core **and** forwarding rules to start, then verify DNS, LuCI, client traffic, and nonempty Providers. A working controller alone is an intermediate state.

## Operational boundaries

- Treat subscription URLs and tokens as credentials. Do not print them in logs, commit them, or paste them into external conversion services unless the user chose that destination.
- A green backend version check or HTTP 200 from `/sub` does not prove the remote Provider fetched nodes. Each Provider may fetch its source directly using `proxy: DIRECT`.
- Keep a local backend bound to `127.0.0.1` unless the user explicitly needs another access path. For a remote browser, prefer an SSH tunnel over changing its listener.
- The historical Kwrt repack, OpenClash Lua fix, and translation dependency exception are **case records**, not universal instructions. Recheck the installed firmware, upstream package, and local source before replaying them.

## Primary sources

- [SubConverter-Extended releases](https://github.com/Aethersailor/SubConverter-Extended/releases) and [native deployment](https://github.com/Aethersailor/SubConverter-Extended/wiki/Native-Deployment)
- [Mihomo remote subscription / Proxy Provider behavior](https://github.com/Aethersailor/SubConverter-Extended/wiki/Remote-Subscriptions)
- [Aethersailor OpenClash setup](https://github.com/Aethersailor/Custom_OpenClash_Rules/wiki/OpenClash-%E8%AE%BE%E7%BD%AE%E6%96%B9%E6%A1%88)
