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
- **Close the TCP port 53 leak**:
  - OpenWrt's default `table inet dnsmasq` hijack rule intercepts `udp dport 53` only. Add TCP port 53 hijack rules in `/etc/openclash/custom/openclash_custom_firewall_rules.sh`, keeping IPv4 and IPv6 as **two separate rules** (nftables rejects combining `meta nfproto { ipv4, ipv6 }` with IPv4-only `ip saddr`):
    - `ip saddr != <adguard_ip> tcp dport 53 counter redirect to :53 comment "DNSMASQ TCP4 HIJACK"`
    - `meta nfproto ipv6 tcp dport 53 counter redirect to :53 comment "DNSMASQ TCP6 HIJACK"`
  - Verify both UDP and TCP probes (`dig @1.1.1.1 example.com A` and `+tcp`) return local Fake-IPs.
- **Domestic direct DNS**: Prefer responsive domestic resolvers (`223.5.5.5#DIRECT`, `119.29.29.29#DIRECT`) over slow or ICMP-dropped legacy servers.
