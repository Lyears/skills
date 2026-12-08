# Serial Benchmarking, Transparent-Proxy Pitfalls, and Wi-Fi / Bufferbloat Tuning

## Diagnostic pitfalls behind a transparent proxy (OpenClash / Mihomo)

- **Default UDP `traceroute` prints `* * *`**: macOS `traceroute` defaults to UDP, which TProxy rules intercept. Always use **`traceroute -I -n -m 8`** (ICMP) to expose upstream hops and detect multi-layer NAT (e.g., bypass gateway -> main router -> optical modem in router mode -> ISP CGNAT).
- **`ping 1.1.1.1` does not measure proxy latency**: Transparent proxies typically intercept TCP/UDP only, not ICMP. High RTT or packet loss on public overseas pings reflects raw ISP international routing; measure proxy health via Mihomo's delay API or real HTTPS requests instead.
- **Interpreting `networkQuality -v` under Fake-IP / Redir**: Very low `Idle Transport` (~5 ms) paired with high `Idle Security` and `ECN Disabled: 100%` indicates TCP is terminated locally by the user-space proxy rather than routed directly in the kernel.
- **Isolating Wi-Fi jitter from wired LAN**: Compare wireless client pings to the router/bypass gateway against wired pings (`bypass-gateway -> main-router -> modem`), which should stay under 1 ms.

## Wi-Fi spectrum, channel, and bandwidth tuning

- **Look beyond SSID counts**: Evaluate RSSI/noise, MCS, idle PHY rate, and gateway ping stddev rather than counting visible SSIDs per band.
- **Distinguish neighbor APs from hidden/MLO BSSIDs**: A strong co-channel entry in `SPAirPortDataType` may be the router's own secondary or MLO BSSID. Verify whether it follows the router after changing channels.
- **Phased 5 GHz A/B tuning (Wi-Fi 6 / 6E / 7 routers)**:
  1. Keep SSID and password unchanged so clients reconnect automatically.
  2. Turn off `TWT` power-saving mode for latency-sensitive desktop clients; place 2.4 GHz on a non-overlapping channel (`1`, `6`, or `11` at `20 MHz`).
  3. First test moving 5 GHz away from congested channels (e.g., to DFS channel `52` at `80 MHz`, waiting ~60s for DFS CAC) and benchmark.
  4. Next A/B test `160 MHz` (`160/80/40/20MHz`) on that channel. Keep `160 MHz` only if throughput and loaded responsiveness improve without sustained jitter, packet loss, or interface error growth (`Ierrs`/`Oerrs`/`Drop`); otherwise revert to `80 MHz`.
- **Know when wireless tuning has hit its ceiling**: Once 5 GHz is stable on a clean `160 MHz` channel with `< 1 ms` gateway ping stddev, `0%` packet loss, high burst MCS, and `networkQuality -s` downlink saturating the ISP tier, further wireless tweaks yield diminishing returns—meaningful gains from that point require wired Ethernet for desktops (eliminating `awdl0` periodic scans) or the bridge-mode + CAKE SQM topology upgrade.

## Bufferbloat and QoS reality check

- **Consumer router QoS behind a masquerading bypass gateway often regresses**: Stock router QoS typically disables hardware NAT offload on low-power router CPUs, and LAN masquerading on the bypass router makes all devices look like one IP to the main router. Always A/B test bidirectional throughput and loaded responsiveness, and disable QoS immediately if throughput collapses.
- **Effective upload bufferbloat mitigations**:
  - **Quick win**: Cap upload bandwidth inside heavy NAS download/sync apps below line uplink capacity.
  - **Structural fix**: Switch the optical modem to Bridge Mode, move PPPoE and **CAKE SQM** onto a capable main router (e.g., x86 OpenWrt), and run the Wi-Fi router in pure wired AP mode.
