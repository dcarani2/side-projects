# Home network security build

A segmented home network where a shared building Wi-Fi connection is the only uplink. The goals: never trust the building network, send all traffic through a VPN that fails closed, filter DNS on hardware I control, and keep logs and metrics locally.

**Started:** 2025, picked back up in August 2026. Planned with AI assistance (Claude), including the build guide.
**Status:** designed and documented in a phased build guide; the physical build isn't finished.

## Design goals

1. The building network is treated as hostile; nothing on my side trusts it.
2. The uplink is used lightly and politely, since it's shared.
3. If the VPN tunnel drops, traffic stops. It never falls back to the open connection.
4. DNS filtering, logs and metrics stay on my own hardware.

## Hardware and roles

| Device | Role | Why |
| --- | --- | --- |
| TP-Link CPE210 | Directional uplink radio only (WISP mode) | Its directional antenna pulls in a weak signal; its built-in router isn't trusted with security |
| OpenWrt One | Router, firewall, VPN endpoint | Firmware maintained by the OpenWrt project itself, not a vendor |
| Older i7 laptop, 16 GB RAM | Proxmox host for Pi-hole, monitoring and storage containers | Plenty of memory; battery removed for always-on use |
| Raspberry Pi 3B+ | Secondary DNS only | A second resolver on separate hardware |
| Mullvad (WireGuard) | Encrypted uplink | |

## Topology

```
Building AP ──(2.4 GHz)──► CPE210  [WISP mode]
                              │
                              ▼
                        OpenWrt One
                        ├─ Firewall zones: lan / wan / vpn / iot
                        ├─ WireGuard VPN (zone: vpn)
                        ├─ Kill switch: no lan → wan forwarding
                        ├─ 5 GHz SSID for main devices
                        └─ 2.4 GHz SSID for IoT, isolated
                              │
                        Gigabit switch
                   ┌──────────┼──────────┐
                   ▼          ▼          ▼
            Proxmox host   Pi 3B+     wired devices
            ├─ Pi-hole     (secondary DNS)
            ├─ Monitoring (Grafana, Loki, Prometheus)
            └─ NAS (Samba)
```

DNS path: clients → Pi-hole → the VPN provider's DNS, through the tunnel. The Pi is the fallback resolver along the same path.

## Key decisions

- **Kill switch through firewall zones,** not a script: the LAN zone has no forwarding rule to the WAN zone, so traffic can only leave through the VPN zone.
- **Browser DNS-over-HTTPS gets turned off or blocked,** because it would let devices bypass Pi-hole entirely.
- **Log storage is capped,** because a full partition can silently break DNS.
- **IoT devices get their own segment** with no route to the main LAN.

## Build phases

The guide walks through the build in order: baseline signal measurement, uplink radio setup, router base configuration, firewall zones, the WireGuard tunnel and kill switch, the DNS chain, the Proxmox host and containers, monitoring, storage, the IoT segment, and a final verification pass (leak tests, kill-switch test, DNS bypass checks).

## What's left

- Finish the physical install and run the verification phase
- Publish a cleaned-up version of the full build guide here
