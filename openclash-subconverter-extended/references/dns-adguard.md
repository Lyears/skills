# Verify OpenClash DNS through AdGuard Home

Use this procedure when OpenClash and a LAN or NAS-hosted AdGuard Home already share DNS duties. Discover the actual ports, forwarding mode, and client DNS first. An optional topology used in the tested setup was:

```text
LAN client → OpenWrt dnsmasq :53 → AdGuard Home :53 → Mihomo :7874
```

AdGuard filters queries before forwarding allowed requests to Mihomo. Mihomo can handle fake-IP and upstream resolution. The separate Mihomo listener avoids sending allowed requests back to the original dnsmasq listener. Check the actual listeners because the ports and chain order can differ.

## Verify the active path

1. Check the client's selected resolver on the active interface. On macOS, `scutil --dns` shows default and scoped resolvers. A manual query to the router verifies that entry point, even on clients that normally use a different DNS setting.
2. Inspect running dnsmasq's generated configuration, such as `/tmp/etc/dnsmasq.conf.*` on OpenWrt, for the effective upstream. Check AdGuard's running service, filtering status, and `dns.upstream_dns`. Verify that the upstream's actual listener belongs to Mihomo. Settings in UCI or YAML are useful context, then confirm what the running services bind and use.
3. From the LAN client, query the usual DNS entry point for an allowed domain and for a domain already blocked by an enabled AdGuard rule. A known advertising hostname such as `pagead2.googlesyndication.com` is a candidate when it matches the configured rules. Run a matched query directly against AdGuard as a control.

```sh
dig @"$router_dns" +tries=1 +time=3 www.baidu.com A
dig @"$router_dns" +tries=1 +time=3 pagead2.googlesyndication.com A
dig @"$adguard_dns" +tries=1 +time=3 pagead2.googlesyndication.com A
```

4. In AdGuard's query log, look only for the designated hostname and your test time. Verify the filtered record for the query sent through the router. The client recorded by AdGuard may be the router's forwarder. The actual blocking response depends on the configured blocking mode, for example `0.0.0.0` or `NXDOMAIN`. An allowed response in the configured Mihomo fake-IP range can be normal.

## Diagnose DNS interruptions and fallback

- Line up times and time zones across OpenClash startup/cron records and AdGuard upstream errors. A timed GeoIP, GeoSite, or Chnroute update may restart the core. AdGuard can then log refusals and timeouts for the Mihomo listener during that interval. Minute-level monitoring can miss a short restart.
- `bootstrap_dns` resolves upstream hostnames. To identify active resolvers, inspect `upstream_dns` and `fallback_dns` as separate fields. Check the actual fallback route from the AdGuard host or container. If that route traverses a router with a catch-all DNS port 53 redirect, the apparent public fallback can be sent back to dnsmasq. A query explicitly addressed to the public resolver that returns the local Mihomo fake-IP is evidence of that interception. It does not establish what happened during an older outage without matching logs or captures.
- An AdGuard UDP limit can be shared by a subnet or a forwarding router. On the tested version, packets over the limit were discarded before query logging. Successful query timings alone cannot rule out those drops. UDP and TCP probes taken during the same incident can narrow the cause. A brief interruption coinciding with upkeep of the upstream service is separate evidence.

Keep log queries scoped to your own probes or export only aggregated timing and error categories. Avoid copying full query logs, complete configuration dumps, or authentication details into shared records.

## Fake-IP cache coherency and anti-leak hardening

- **Do not pair AdGuard `cache_optimistic: true` with OpenClash `store_fakeip='0'`.**
  When AdGuard Home sits in front of Mihomo Fake-IP (`dnsmasq -> AdGuard -> Mihomo:7874`), restarting OpenClash without `store_fakeip='1'` wipes Mihomo's in-memory `198.18.0.0/16` mapping table. An optimistic cache on AdGuard will keep returning pre-restart `198.18.x.x` addresses for hours, causing Mihomo to dial literal `198.18.x.x` to remote proxies and time out (visible in `/tmp/openclash.log` as `--> 198.18.x.x:443` instead of a hostname).
  - Recommended baseline: enable `openclash.config.store_fakeip='1'` on OpenWrt and keep `cache_optimistic: false` on AdGuard Home. After any restart that clears Fake-IPs, flush AdGuard's cache (container restart or cache clear) and flush client DNS (`dscacheutil -flushcache` on macOS).
- **AdGuard settings behind a forwarding router on a private LAN**:
  - Set `enable_dnssec: false` when the sole upstream is Mihomo Fake-IP (Fake-IP responses cannot carry valid DNSSEC signatures).
  - Default `ratelimit: 100` with `ratelimit_subnet_len_ipv4: 24` puts the entire `/24` LAN into one shared bucket; on a trusted home LAN, set `ratelimit: 0` or add the forwarding router IP to `ratelimit_whitelist`.
  - Avoid plaintext domestic `fallback_dns` entries (such as `tcp://114.114.114.114`) so overseas queries cannot leak during brief Mihomo restarts.
- **Unify UDP + TCP port 53 hijack in a dedicated nftables table (not `table inet dnsmasq`) to prevent latent UDP 53 forwarding loops**:
  - OpenWrt's built-in `dhcp.@dnsmasq[0].dns_redirect='1'` creates `table inet dnsmasq` with `udp dport 53 redirect to :53` **without excluding `<adguard_ip>`**, and `/etc/init.d/dnsmasq` destroys and recreates `table inet dnsmasq` on every reload (wiping any manual rules). When AdGuard Home runs in a separate LAN/macvlan container whose default gateway is `<router_ip>`, leaving `table inet dnsmasq` active means adding any external UDP 53 upstream to AdGuard triggers an immediate forwarding loop (`AdGuard -> external:53 -> hijacked to dnsmasq:53 -> AdGuard:53`).
  - Instead, disable `dhcp.@dnsmasq[0].dns_redirect='0'`, remove `table inet dnsmasq`, and define a single dedicated table (`table inet openclash_dns_guard`) atomically via `nft -f -` (`table inet ...` + `delete table inet ...` + `table inet ... { ... }`) in `/etc/openclash/custom/openclash_custom_firewall_rules.sh` (re-applied automatically on OpenClash starts and `fw4` reloads via `/var/etc/openclash.include`). Apply the new guard table **before** deleting `table inet dnsmasq` so hijacking has zero gap, and keep IPv4 and IPv6 as **two separate rules** (nftables rejects combining `meta nfproto { ipv4, ipv6 }` with IPv4-only `ip saddr`):
    - `ip saddr != <adguard_ip> meta l4proto { tcp, udp } th dport 53 counter redirect to :53 comment "OC DNS4 HIJACK"`
    - `meta nfproto ipv6 meta l4proto { tcp, udp } th dport 53 counter redirect to :53 comment "OC DNS6 HIJACK"`
  - Note: OpenClash runs `set_firewall` asynchronously after core startup; wait a few seconds after API readiness before checking the guard table. Verify both LAN client UDP/TCP hijacking (`dig @223.5.5.5` and `dig +tcp @223.5.5.5` against a blocked ad domain return `0.0.0.0`) **and** AdGuard loop-safety (querying `223.5.5.5` from inside the AdGuard container reaches the real upstream directly without hijacking or looping).
- **Domestic direct DNS**: Prefer responsive domestic resolvers (`223.5.5.5#DIRECT`, `119.29.29.29#DIRECT`) over slow or ICMP-dropped legacy servers.
- **Audit `dnsmasq` against silent upstream leaks (`noresolv='0'` + `allservers='1'`)**:
  - When OpenClash uses `enable_redirect_dns='0'`, check `/var/etc/dnsmasq.conf.*` and `uci show dhcp.@dnsmasq[0]` after any restart. If `noresolv='0'` and `resolvfile='/tmp/resolv.conf.d/resolv.conf.auto'` (pointing at the main router/ISP DNS) remain alongside `allservers='1'`, `dnsmasq` races AdGuard against the upstream router—causing intermittent ad-block bypasses and poisoned overseas answers on devices still querying the router.
  - Hardening baseline: set `dhcp.@dnsmasq[0].noresolv='1'`, delete `dhcp.@dnsmasq[0].resolvfile`, set `dhcp.@dnsmasq[0].allservers='0'`, remove any stale `min_ttl` (which would pin Fake-IPs for hours if caching were ever enabled), and ensure `openclash.config.dnsmasq_noresolv='1'` so OpenClash restarts do not revert it. Verify with 10 consecutive `dig @<router_ip>` probes (0 poisoned IPs, 0 ad-block misses).
- **Check `chnroute_pass` CRLF corruption and stale `dnsmasq` static domains**:
  - Windows `\r\n` line endings in `/etc/openclash/custom/openclash_custom_chnroute_pass.list` embed literal `\r` inside generated `/tmp/dnsmasq.*.d/dnsmasq_openclash_chnroute_pass.conf` (`nftset=/domain\r/...`), breaking those `nftset` entries; strip `\r` with `tr -d '\r'` and reload `dnsmasq`.
  - Audit `uci show dhcp` static `domain` entries against live router/service IPs (fixing stale entries such as an old router IP), while preserving single-label hostnames needed under `domainneeded='1'` and any records relied on by companion deploy scripts or AdGuard-restart fallback.

## Three-layer ad-blocking and anti-bypass hardening

Avoid duplicating giant domain adlists in both AdGuard Home and Mihomo. Split responsibilities across three complementary layers so domain filtering stays observable/reversible in AdGuard while bypass channels (HTTPDNS, DoT, hardcoded IPs) are sealed at the router:

1. **Layer 1 — AdGuard Home (primary domain filter & log hygiene)**:
   - A single default Western list (`AdGuard DNS filter`) misses domestic mobile app splash ads, OEM telemetry, and HTTPDNS endpoints. Curate a compact, low-false-positive combination rather than stacking overlapping megafilters:
     - **Balanced baseline**: `AdGuard DNS filter` + `AWAvenue Ads Rule` (lightweight mobile splash/domestic SDK list) + `HaGeZi Multi NORMAL` (broad ad/tracker/telemetry with minimal breakage).
     - **Stricter tier (optional)**: swap `HaGeZi Multi NORMAL` for `HaGeZi Multi Pro` and add `Anti-AD`.
   - Sample recent `querylog.json` to find environment-specific leaks (for example, domestic HTTPDNS domains `pdns.dnspod.cn`, `httpdns.alicdn.com`, `httpdns-api.aliyuncs.com`, `dig.bdurl.net`, or persistent app telemetry) and block them cleanly in `user_rules` so they resolve to `0.0.0.0` before ever leaving the LAN.
   - **Querylog bloat prevention**: Busy LANs (~300k queries/day) grow `querylog.json` to multiple gigabytes under a `90d` retention window. Set `querylog.interval: 7d`, `statistics.interval: 7d` (or `30d`), and `filters_update_interval: 12`, then remove oversized rotated `querylog.json*` files while the container is stopped.
2. **Layer 2 — OpenClash / Mihomo (`openclash_custom_overwrite.sh` traffic-layer backstop)**:
   - Add `GEOSITE,category-httpdns-cn,REJECT` (included in Loyalsoldier `GeoSite.dat`) and `DST-PORT,853,REJECT` **above** broad domestic `DIRECT` rules (such as vendor `GEOSITE` rules) so vendor HTTPDNS domains are not short-circuited to `DIRECT`.
   - Confirm neither AdGuard Home nor Mihomo itself uses `tls://` port 853 upstreams before blocking `DST-PORT,853`.
   - Prefer `REJECT` over `REJECT-DROP` so mobile apps fail fast instead of stalling on ad timeouts.
3. **Layer 3 — Dedicated nftables guard table (`china_ip_route='1'` backstop)**:
   - **Critical interaction with `china_ip_route='1'`**: Because mainland China IPs bypass Mihomo in kernel space, LAN traffic to domestic DoT servers (e.g., `223.5.5.5:853`) and hardcoded domestic HTTPDNS IPs (`203.107.1.1`, `119.29.29.98`, `119.29.29.99` on TCP 80/443) **never enters Mihomo** and traverses the kernel `forward` chain directly.
   - Add a `forward` filter chain (`priority filter - 5`) inside `table inet openclash_dns_guard` (excluding `<adguard_ip>`):
     - `ip saddr != <adguard_ip> meta l4proto { tcp, udp } th dport 853 counter reject comment "OC BLOCK DOT4 853"`
     - `meta nfproto ipv6 meta l4proto { tcp, udp } th dport 853 counter reject comment "OC BLOCK DOT6 853"`
     - `ip saddr != <adguard_ip> ip daddr { 119.29.29.98, 119.29.29.99, 203.107.1.1 } tcp dport { 80, 443 } counter reject comment "OC BLOCK HTTPDNS IP"`
   - Use `forward` (not `prerouting`) because nftables only permits `reject` in `input`/`forward`/`output`, and restrict HTTPDNS IP rules to TCP 80/443 without touching DNS port 53 resolvers (e.g., `119.29.29.29:53`).

### End-to-end verification checklist

- **Domain blocking**: `dig +short` against known ad, telemetry, and HTTPDNS domains returns `0.0.0.0` (or the configured blocking mode).
- **UDP/TCP 53 hijack & AdGuard loop-safety**: both `dig @223.5.5.5` and `dig +tcp @223.5.5.5` from a LAN client against a blocked domain return `0.0.0.0` (and increment `OC DNS4 HIJACK`), while running `nslookup <blocked_domain> 223.5.5.5` from inside the AdGuard container reaches real `223.5.5.5` directly (proving `<adguard_ip>` is exempted from UDP 53 hijacking and cannot loop). Confirm `table inet dnsmasq` does not reappear after `/etc/init.d/dnsmasq reload`.
- **Domestic DoT & hardcoded HTTPDNS IPs**: `nc -z -w 3 223.5.5.5 853` and `curl -sI --max-time 3 https://203.107.1.1/` are refused immediately and increment the `forward` chain counters.
- **Overseas DoT (Redirect-mode trap)**: `nc -z 1.1.1.1 853` can falsely report `succeeded` under OpenClash Redirect mode because the local proxy listener completes the TCP handshake before Mihomo applies `DST-PORT,853,REJECT`. Verify with `openssl s_client -connect 1.1.1.1:853` and confirm an immediate reset (`errno=54` / no peer certificate).
- **Zero-breakage check**: probe key domestic and overseas endpoints (HTTP 200/204) after applying rules.

## Placement, direct-client cutover, and MosDNS trade-offs

- **NAS Docker vs. soft-router placement (All-in-One hosts)**:
  - When OpenWrt runs as a VM on the same NAS host (e.g., Unraid) and has a small `/overlay` (e.g., `< 1 GB`), keep AdGuard Home in a NAS macvlan Docker container rather than moving it onto OpenWrt. Same-host placement gives no extra hardware fault isolation, while keeping AdGuard on NAS storage prevents querylogs/filter lists from filling `/overlay` and preserves config across firmware upgrades.
- **Per-client visibility without touching main-router DHCP**:
  - For clients using manual bypass-gateway Wi-Fi settings, keep `Gateway = <router_ip>` and point `DNS = <adguard_ip>` only (omit `<router_ip>` as secondary DNS to avoid OS fallback polling). This removes one hop (`client -> AdGuard -> Mihomo`), exposes per-device query/block stats in AdGuard, and still preserves `<router_ip>` UDP/TCP 53 hijack as a backstop for apps with hardcoded public DNS.
  - **Pre-cutover prerequisite — migrate local custom domains first**: Before pointing any client directly to AdGuard, inspect `uci show dhcp` for custom `domain` entries. Without matching entries in AdGuard `filtering.rewrites` (wildcard or exact) plus `[/lan/]<router_ip>:53` in `dns.upstream_dns` (safe when `dnsmasq` sets `local='/lan/'`), local domains forwarded to Mihomo will receive `198.18.x.x` Fake-IPs and break. Verify both `A` and `AAAA` directly against `<adguard_ip>` before cutover.
  - **Do not point the NAS host itself at its own macvlan AdGuard container**: Always test host-to-container reachability (`nslookup <domain> <adguard_ip>` from the NAS host) before changing host DNS. Without Docker's `Host access to custom networks` (`shim-br0`), the NAS host receives `host unreachable` for its own `br0` macvlan container. Keeping the NAS host (and inherited bridge containers) pointing at `<router_ip>` avoids both macvlan isolation outages and boot-time chicken-and-egg DNS deadlocks before Docker starts.
- **When NOT to add MosDNS**:
  - Community 4-layer tutorials (`dnsmasq -> AdGuardHome -> MosDNS -> OpenClash`) typically strip OpenClash down to `GEOIP,CN,DIRECT` + `MATCH,Proxy` while disabling subscription auto-updates and sniffing. If the router already runs Mihomo `Fake-IP` + `respect-rules: true` + `china_ip_route='1'` with fine-grained multi-provider rules (AI pinning, streaming quota steering, `sub-rules`), overseas Fake-IP queries already avoid domestic DNS leaks and domestic traffic already bypasses the proxy in kernel space—adding MosDNS adds maintenance overhead and `/overlay` pressure without meaningful gain.

## Diagnosing filter false positives

- **Classic symptom — "fails on Wi-Fi on first launch, works on cellular, then keeps working back on Wi-Fi"**:
  - Strongly indicates an app's first-run device-integrity/attestation or config-bootstrap endpoint was blocked by a DNS filter, while cellular bypassed AdGuard and cached the session token locally (e.g., `HaGeZi Multi NORMAL` blocking `tdid.m.qq.com` and `appsupport.qq.com` breaks QQ Security Center's initial token fetch and triggers rapid `AAAA` retry loops).
  - **Triage**: Filter `querylog.json` by the affected client's IP within the exact second-level launch window, inspect `IsFiltered: true` hits adjacent to the app's primary domain, and add targeted exceptions (`@@||<domain>^`) in AdGuard `user_rules` rather than disabling the entire blocklist.
