# Bypass-Gateway Tuning, Multi-Provider Routing, and Reconnect Diagnostics

## Architecture split: SubConverter-Extended vs. `openclash_custom_overwrite.sh`

- Keep **SubConverter-Extended** focused on upstream template conversion and merging subscriptions into `proxy-providers`, so upstream ruleset updates stay automatic.
- Keep **router-specific customizations** in `/etc/openclash/custom/openclash_custom_overwrite.sh` as a single source of truth. SubConverter `.ini` templates cannot generate Mihomo `sub-rules` (e.g., per-client-IP download policies), cannot isolate groups strictly by `Provider_XXXXXX` (`use:`), and do not cleanly own runtime DNS or Mihomo engine overrides.
- **Quick Start rebuild trap**: `/etc/init.d/openclash restart` enters Quick Start Mode and skips `openclash_custom_overwrite.sh` when the cached runtime YAML (`/etc/openclash/<config>.yaml`) already exists. After editing the overwrite script:
  1. Back up `/etc/openclash/custom/openclash_custom_overwrite.sh` and `/etc/config/openclash`.
  2. Validate syntax first: `sh -n /etc/openclash/custom/openclash_custom_overwrite.sh` and pipe the embedded Ruby block to `ruby -c`.
  3. Delete only the cached runtime file `/etc/openclash/<config>.yaml` (never the source under `/etc/openclash/config/`), then run `/etc/init.d/openclash restart`.
- **Inspecting AGE-encrypted runtime YAML & pruning orphaned rule-providers**:
  - OpenClash encrypts runtime YAML files with AGE; load them via `ruby -ryaml -rYAML -I /usr/share/openclash` (plain `YAML.load_file` returns empty sections).
  - After changing upstream templates or rule-providers, prune orphaned legacy files in `/etc/openclash/rule_provider/` that are no longer referenced by the active config (BusyBox `find` lacks `-delete`; use `-exec rm -f {} +`).

## Single-arm bypass gateway kernel and firewall tuning

- **Disable ICMP redirects** in `/etc/sysctl.conf` (survives sysupgrade) and apply with `sysctl -p`:

  ```ini
  net.ipv4.conf.all.send_redirects=0
  net.ipv4.conf.default.send_redirects=0
  net.ipv4.conf.br-lan.send_redirects=0
  net.ipv4.conf.all.accept_redirects=0
  net.ipv4.conf.default.accept_redirects=0
  net.ipv4.conf.br-lan.accept_redirects=0
  ```

  Verify `OutRedirects` in `/proc/net/snmp` stops incrementing; this eliminates asymmetric routing and `ct state invalid` NAT-leakage drops in `fw4 accept_to_lan`.
- **Disable flow offloading on virtualized single-NIC OpenWrt VMs** (`flow_offloading='0'`, `flow_offloading_hw='0'`): avoids conntrack/OpenClash conflicts with negligible CPU overhead on x86 VMs.
- **Bypass mainland China IPs in kernel space**: enable `openclash.config.china_ip_route='1'` so real domestic IPs route directly in the kernel while Fake-IP (`198.18.0.0/16`) and overseas IPs still enter Mihomo.
- **Router-appropriate Mihomo core settings** (align both UCI and `openclash_custom_overwrite.sh`):
  - `find-process-mode: off` (avoids per-connection `/proc` scans on a forwarding router)
  - `tcp-concurrent: true`
  - `geodata-loader: standard` (when router RAM is ample)
  - `store_fakeip: 1`

## Multi-provider quota protection and policy guardrails

- **Do not hardcode volatile `Provider_XXXXXX` hashes** for subscriptions whose URLs may rotate. SubConverter hashes subscription URLs; resolve the high-quota provider dynamically (e.g., the HTTP provider whose key differs from the fixed precious-quota provider) so policies survive subscription updates.
- **Protect precious-quota providers from heavy traffic**:
  - Never mix a high-quota provider and a precious-quota provider in one flat `url-test` for streaming, video, gaming downloads, or bulk transfers.
  - Prefer **in-place region upgrades with hidden helpers** to keep the Mihomo UI clean: convert native region groups into `fallback` groups backed by two `hidden: true` `url-test` helper groups (`<Region> · HighQuota` using `[<high_quota_provider>]` -> `<Region> · Backup` using `[<precious_provider>]`, both with `tolerance: 50` and the **same** probe URL as the parent `fallback`), and mark internal download-policy helper groups `hidden: true` as well.
  - Disable `openclash.config.stream_auto_select='0'` when managing streaming groups via overwrite script; otherwise `openclash_streaming_unlock.lua` periodically overwrites groups to precious-quota or dead nodes and closes active connections.
  - Apply metadata pseudo-node exclusions (e.g., quota/expiry notices) to **every** group with `use:` (including `select` groups, not only `url-test`).
  - After adding or renaming groups, update live `Selector` selections via Mihomo's `PUT /proxies/<group>` API so `cache.db` stops pinning stale choices.
- **Preserve pinned AI / stability-critical groups**: When optimizing bandwidth distribution, leave explicitly pinned AI or stability-critical groups untouched unless the user requests changes.

## Diagnosing client reconnects, TLS EOF, and HTTP 403

1. **Correlate restarts before blaming proxy nodes**: Clients routing through the bypass router disconnect for 5–10s (`peer closed connection without sending TLS close_notify`) whenever OpenClash restarts. Compare client error timestamps against `/etc/openclash/<config>.yaml` mtimes first.
2. **Target-specific `tls handshake eof`, `tolerance: 0` flapping, and nested `fallback` URL mismatch**:
   - A node that passes `gstatic.com/generate_204` can still drop 50–100% of TLS handshakes to a specific target (e.g., `chatgpt.com`).
   - Do not overwrite a group's `tolerance: 50` with a blanket `tolerance: 0` loop—0 ms tolerance flips exit IPs on 1 ms jitter and breaks long-lived WebSockets.
   - **Mihomo nested `fallback` trap**: When a `fallback` group contains child proxy groups (`url-test`), Mihomo checks each child's alive status strictly for the `fallback` group's own `url`. If the `fallback` group uses a different probe URL than its backup child groups, Mihomo treats the backup children as having no history (dead) and stays stuck on `proxies[0]` even when `proxies[0]` times out. Always keep probe URLs identical across parent `fallback` and child groups—or collapse into a **single flat `url-test` group** (`tolerance: 50`, curated regex `filter` excluding flaky lines and including healthy cross-region TCP backups) to eliminate nesting entirely.
3. **Cloudflare `403` on web panels behind WAF**:
   - Route `DOMAIN-SUFFIX,<panel_domain>` to a dedicated `url-test` probing `https://<panel_domain>/` with `expected-status: '200/301/302'` so exit IPs blocked by Cloudflare WAF (`403`) are excluded automatically.
4. **Stale / `403` Provider fetches**:
   - Check `updatedAt`, dead-node ratios, and `/tmp/openclash.log` for `pull error: 403`. Probe with redacted `curl` to separate invalid/rotated tokens from User-Agent or WAF blocks, and never delete the working local cache YAML until a fresh pull succeeds.
5. **Separating local DNS regressions from peak-hour proxy congestion**:
   - Whenever a user reports "proxy feels slow after a DNS change," run `curl -s -o /dev/null -w "dns=%{time_namelookup}s tls=%{time_appconnect}s ttfb=%{time_starttransfer}s total=%{time_total}s"` plus direct `dig` timings first to rule out local DNS/Wi-Fi, then trigger `GET /providers/proxies/<provider>/healthcheck` on Mihomo to inspect live alive ratios and per-node latency (evening peak congestion can push even premium lines from ~180 ms to 700–1300 ms).
6. **High-volume STUN query storms (`100k+/day`)**:
   - If AdGuard logs show a single STUN host (e.g., `stun.l.google.com`) dominating query counts, check `/proc/net/nf_conntrack` on the router for `dport=19302` or `dport=3478` to pinpoint the exact source IP. A common cause is `fake-ip-filter` resolving real overseas STUN IPs while a downloader's `sub-rule` routes non-standard ports `DIRECT`, leaving every UDP `19302` probe `[UNREPLIED]` and triggering an endless DNS retry loop.
