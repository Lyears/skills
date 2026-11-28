# Bypass-Gateway Tuning, Multi-Provider Routing, and Reconnect Diagnostics

## Architecture split: SubConverter-Extended vs. `openclash_custom_overwrite.sh`

- Keep **SubConverter-Extended** focused on upstream template conversion and merging subscriptions into `proxy-providers`, so upstream ruleset updates stay automatic.
- Keep **router-specific customizations** in `/etc/openclash/custom/openclash_custom_overwrite.sh` as a single source of truth. SubConverter `.ini` templates cannot generate Mihomo `sub-rules` (e.g., per-client-IP download policies), cannot isolate groups strictly by `Provider_XXXXXX` (`use:`), and do not cleanly own runtime DNS or Mihomo engine overrides.
- **Quick Start rebuild trap**: `/etc/init.d/openclash restart` enters Quick Start Mode and skips `openclash_custom_overwrite.sh` when the cached runtime YAML (`/etc/openclash/<config>.yaml`) already exists. After editing the overwrite script:
  1. Back up `/etc/openclash/custom/openclash_custom_overwrite.sh` and `/etc/config/openclash`.
  2. Validate syntax first: `sh -n /etc/openclash/custom/openclash_custom_overwrite.sh` and pipe the embedded Ruby block to `ruby -c`.
  3. Delete only the cached runtime file `/etc/openclash/<config>.yaml` (never the source under `/etc/openclash/config/`), then run `/etc/init.d/openclash restart`.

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
  - Build paired `<Category> · HighQuota` (`url-test`, `use: [<high_quota_provider>]`, `tolerance: 50`) + `<Category> · HighQuotaFirst` (`fallback` to mixed/precious groups) for streaming, social, gaming, manual/fallback, and download clients.
  - Disable `openclash.config.stream_auto_select='0'` when managing streaming groups via overwrite script; otherwise `openclash_streaming_unlock.lua` periodically overwrites groups to precious-quota or dead nodes and closes active connections.
  - Apply metadata pseudo-node exclusions (e.g., quota/expiry notices) to **every** group with `use:` (including `select` groups, not only `url-test`).
  - After adding new preferred groups, update live `Selector` selections via Mihomo's `PUT /proxies/<group>` API so `cache.db` stops pinning stale choices.
- **Preserve pinned AI / stability-critical groups**: When optimizing bandwidth distribution, leave explicitly pinned AI or stability-critical groups untouched unless the user requests changes.

## Diagnosing client reconnects, TLS EOF, and HTTP 403

1. **Correlate restarts before blaming proxy nodes**: Clients routing through the bypass router disconnect for 5–10s (`peer closed connection without sending TLS close_notify`) whenever OpenClash restarts. Compare client error timestamps against `/etc/openclash/<config>.yaml` mtimes first.
2. **Target-specific `tls handshake eof` and `tolerance: 0` flapping**:
   - A node that passes `gstatic.com/generate_204` can still drop 50–100% of TLS handshakes to a specific target (e.g., `chatgpt.com`).
   - Do not overwrite a group's `tolerance: 50` with a blanket `tolerance: 0` loop—0 ms tolerance flips exit IPs on 1 ms jitter and breaks long-lived WebSockets.
   - Fix by isolating verified stable nodes into a dedicated `url-test` probing the actual target (with explicit `expected-status` and `tolerance: 50`), wrapped in a `fallback` group.
3. **Cloudflare `403` on web panels behind WAF**:
   - Route `DOMAIN-SUFFIX,<panel_domain>` to a dedicated `url-test` probing `https://<panel_domain>/` with `expected-status: '200/301/302'` so exit IPs blocked by Cloudflare WAF (`403`) are excluded automatically.
4. **Stale / `403` Provider fetches**:
   - Check `updatedAt`, dead-node ratios, and `/tmp/openclash.log` for `pull error: 403`. Probe with redacted `curl` to separate invalid/rotated tokens from User-Agent or WAF blocks, and never delete the working local cache YAML until a fresh pull succeeds.
