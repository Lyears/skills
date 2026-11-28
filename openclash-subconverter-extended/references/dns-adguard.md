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
- **Close the TCP port 53 leak in a dedicated nftables table (not `table inet dnsmasq`)**:
  - OpenWrt's default `table inet dnsmasq` hijack rule intercepts `udp dport 53` only, **and `/etc/init.d/dnsmasq` destroys and recreates `table inet dnsmasq` on every reload**—any custom TCP 53 rules inserted into `table inet dnsmasq` will silently vanish after a `dnsmasq` reload.
  - Instead, define a dedicated table (e.g., `table inet openclash_dns_guard`) atomically via `nft -f -` (`table inet ...` + `delete table inet ...` + `table inet ... { ... }`) in `/etc/openclash/custom/openclash_custom_firewall_rules.sh` (automatically re-applied on OpenClash starts and `fw4` reloads via `/var/etc/openclash.include`). Keep IPv4 and IPv6 as **two separate rules** (nftables rejects combining `meta nfproto { ipv4, ipv6 }` with IPv4-only `ip saddr`):
    - `ip saddr != <adguard_ip> tcp dport 53 counter redirect to :53 comment "OC TCP4 DNS HIJACK"`
    - `meta nfproto ipv6 tcp dport 53 counter redirect to :53 comment "OC TCP6 DNS HIJACK"`
  - Note: OpenClash runs `set_firewall` asynchronously after core startup; wait a few seconds after API readiness before checking the guard table. Verify both UDP and TCP probes (`dig @1.1.1.1 example.com A` and `+tcp`) return local Fake-IPs.
- **Domestic direct DNS**: Prefer responsive domestic resolvers (`223.5.5.5#DIRECT`, `119.29.29.29#DIRECT`) over slow or ICMP-dropped legacy servers.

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
- **UDP/TCP 53 hijack**: both `dig @1.1.1.1` and `dig +tcp @1.1.1.1` return local Fake-IPs and increment `OC TCP4 DNS HIJACK`.
- **Domestic DoT & hardcoded HTTPDNS IPs**: `nc -z -w 3 223.5.5.5 853` and `curl -sI --max-time 3 https://203.107.1.1/` are refused immediately and increment the `forward` chain counters.
- **Overseas DoT (Redirect-mode trap)**: `nc -z 1.1.1.1 853` can falsely report `succeeded` under OpenClash Redirect mode because the local proxy listener completes the TCP handshake before Mihomo applies `DST-PORT,853,REJECT`. Verify with `openssl s_client -connect 1.1.1.1:853` and confirm an immediate reset (`errno=54` / no peer certificate).
- **Zero-breakage check**: probe key domestic and overseas endpoints (HTTP 200/204) after applying rules.
