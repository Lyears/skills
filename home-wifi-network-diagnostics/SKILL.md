---
name: home-wifi-network-diagnostics
description: >-
  Diagnose and optimize home Wi-Fi, LAN routing, multi-layer NAT, and bufferbloat
  for macOS clients behind a Wi-Fi router and optional OpenWrt/OpenClash bypass gateway.
  Use when the user asks to diagnose Wi-Fi or network bottlenecks, scan channels,
  tune router wireless settings (channel, 80/160 MHz, TWT, QoS), or run before/after
  network quality benchmarks.
---

# Home Wi-Fi & Network Diagnostics

Use this skill for evidence-driven home Wi-Fi and latency optimization with strict serial benchmarking, transparent-proxy awareness, and safe rollback.

## Workflow

1. **Record a rollback baseline before any edit**: Capture current router wireless/QoS settings verbatim (and SSH config backups if tuning a bypass gateway).
2. **Run all benchmarks strictly serially** (never overlap ping, DNS, and throughput/load tests):
   - Live Wi-Fi stats (`system_profiler -json SPAirPortDataType`) and interface errors (`netstat -I <iface> -bdn`)
   - 30-packet pings to main router, bypass gateway (if present), and a domestic reference IP (e.g., `223.5.5.5`)
   - DNS latency and UDP/TCP port 53 leak checks
   - Real domestic and overseas HTTPS TTFB (`curl`)
   - `networkQuality -v` (bidirectional) and `networkQuality -v -s` (separate uplink/downlink)
3. **Change one layer at a time** and re-run the identical serial benchmark after each change; roll back immediately on regression. Read [benchmark-and-wifi-tuning.md](references/benchmark-and-wifi-tuning.md) for transparent-proxy pitfalls, 5 GHz channel/160 MHz A/B tuning, and bufferbloat/QoS guidance.
