# Home Network Lab: Segmented, Hardened, Monitored

A physical home lab built to practice the work of a NOC technician, network analyst, and junior network engineer. Everything here is documented so it can be rebuilt from scratch.

**Status:** Phase 1 complete (Layer 2/3 foundation, internet access, device hardening). Monitoring and firewall phases in progress.

---

## Goals

- Build a segmented network the way a production environment would be, with management, servers, clients, IoT, and guest traffic kept separate
- Harden aging equipment (the 2911 router is end-of-life) with layered security
- Document every step, including failures, so the work is repeatable
- Build toward NOC-style monitoring, alerting, and incident write-ups

## Hardware

| Device | Hostname | Role |
|---|---|---|
| Cisco 2911 router | R1 | Inter-VLAN routing, NAT, DHCP |
| Cisco 2960 switch | SW2 | Distribution, spanning-tree root |
| Cisco 2960 switch | SW1 | Access layer |
| HP EliteDesk (4 CPU, 16 GB RAM) | pve01 | Proxmox VE hypervisor ("network box") |
| Home router (ISP gateway) | n/a | Upstream internet, sits in front of R1 |

## Topology

> **Diagram:** `docs/topology.png` (draw.io source in `docs/topology.drawio`)

```
Internet -> Home router -> R1 (Gi0/0 WAN)
                           R1 (Gi0/1 trunk) -> SW2 (distribution) -> SW1 (access) -> pve01
```

The 2911 sits behind the home router, so it is never directly exposed to the internet. Lab traffic is NATed by R1, then NATed again by the home router (double NAT). That is intentional: it protects the end-of-life router and keeps lab VLANs unreachable from the home network.

## VLAN design

| VLAN | Name | Subnet | Status |
|---|---|---|---|
| 10 | Management | 10.10.10.0/27 | Built |
| 20 | Servers | 10.10.20.0/27 | Built |
| 30 | Clients | 10.10.30.0/27 | Built |
| 40 | IoT | 10.10.40.0/27 | Built |
| 50 | Guest | 10.10.50.0/27 | Built |
| 60 | Wireless | 10.10.60.0/27 | Reserved |
| 70 | DMZ | 10.10.70.0/27 | Reserved |
| 99 | Parking / native | none | Built |

**Design decisions**

- **/27 subnets.** Each VLAN needs only a handful of hosts, so /27 (30 usable) is sized to need. The VLAN number is the third octet, so the VLAN is readable straight from any IP address during troubleshooting.
- **Gateway is always .1.** Static devices use the low addresses, and DHCP pools sit above them.
- **Native VLAN 99** on all trunks, with no devices in it, so untagged frames cannot leak into a real VLAN.
- **Trunks allow only VLANs 10-50.** Reserved VLANs get added when they are built.
- **Distribution switch is the STP root**, so traffic flows the way the design intends.

## IP addressing (static)

| Device | VLAN | IP |
|---|---|---|
| R1 (gateway) | 10 | 10.10.10.1 |
| SW1 | 10 | 10.10.10.2 |
| SW2 | 10 | 10.10.10.3 |
| pve01 (Proxmox) | 10 | 10.10.10.10 |
| Admin workstation | 10 | 10.10.10.20 |

Planned: firewall VM, Zabbix monitoring, syslog, and a Linux automation host.

## Switch port map (SW1)

| Port | Use |
|---|---|
| Gi1/0/3 | pve01 (access, VLAN 10) |
| Gi1/0/4 - 8 | Reserved admin/test ports (access, VLAN 10) |
| Uplink | Trunk to SW2 |

## Build order

1. **Layer 2.** VLANs created on both switches, trunks between SW1, SW2, and R1, native VLAN 99, allowed VLAN lists.
2. **Layer 3.** Router-on-a-stick on R1 with a subinterface per VLAN, DHCP pools for Clients, IoT, and Guest.
3. **Proxmox.** Installed on the EliteDesk in VLAN 10 with a static IP.
4. **Internet.** R1 WAN connected to the home router, NAT overload on R1, Proxmox repositories switched to no-subscription and fully updated.
5. **Hardening.** Applied to all three Cisco devices after connectivity was verified, one device at a time.

Each step was verified before the next one started, and configs were saved as dated baselines before any change.

## Security hardening applied

- SSH version 2 only, with 2048-bit RSA keys. Telnet disabled.
- Local admin account and `enable secret` (hashed), with unique credentials per device
- `service password-encryption` enabled
- HTTP and HTTPS servers disabled
- Login blocking after repeated failed attempts
- VTY access restricted to the Management VLAN by ACL
- Console and VTY exec timeouts, plus a login banner
- Router-specific: source routing off, small TCP/UDP servers off, CDP disabled on the WAN interface

## Verification

- `show interfaces trunk` and `show vlan brief` on both switches: native VLAN 99, VLANs 10-50 active and forwarding
- R1 reaches SW1, SW2, and pve01 across the trunk chain
- Internet reachable from R1 and from Proxmox, DNS resolving
- SSH to each device works from the management VLAN
- Configs saved before and after hardening

> Add screenshots here: trunk status, R1 routing table, NAT translations, SSH test.

## Lessons learned

- **Console first.** Building over the console cable means a bad change can never lock you out of the device.
- **Layer by layer.** Connectivity first, security second. Changing several things at once makes failures impossible to isolate.
- **Match both ends of a trunk.** Native VLAN and allowed-list mismatches are the most common Layer 2 failure.
- **Subnet mask matters.** One wrong prefix length on the Proxmox install would have broken gateway reachability.
- **Baseline before changing.** Dated config snapshots made every step reversible.
- **Hashed passwords cannot be recovered.** They can only be reset, so a password manager is part of the process.

## Roadmap

- [ ] Inter-VLAN ACLs (isolate IoT and Guest)
- [ ] Port security, DHCP snooping, dynamic ARP inspection
- [ ] NTP and centralized syslog
- [ ] Zabbix monitoring of all devices via SNMP, with alerting
- [ ] Firewall VM (OPNsense) and a second NIC for a clean design
- [ ] Ansible config backups, stored in Git
- [ ] Controlled "break and fix" scenarios with incident write-ups
- [ ] DMZ and wireless VLANs
- [ ] Active Directory on a second Proxmox node

## Repository layout

```
/configs     Sanitized device configs (baseline and post-hardening)
/docs        Topology diagram, IP plan, design notes
/incidents   Incident reports (coming soon)
```

*Configs in this repo have passwords, hashes, and SNMP strings removed.*
