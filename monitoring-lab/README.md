# Monitoring Lab: Zabbix + SNMPv3 on a Segmented Home Network

A NOC-style monitoring build on real hardware. A Zabbix server watches a Cisco router and two Cisco switches over **SNMPv3 (authPriv)**, checks a Proxmox hypervisor with ICMP, raises problems when links fail, and sends notifications to Discord. I broke things on purpose, wrote up each incident, and kept a log of every issue I hit while building it.

**Last updated:** December 2026

## Highlights

- Zabbix 7.0 LTS on an Ubuntu Server VM (Proxmox), monitoring **4 devices**: Odin (Cisco 2911), Loki and THOR (Cisco 2960), and pve01 (Proxmox host)
- **SNMPv3 with authentication and encryption** (SHA + AES-128), restricted by ACL so only the monitoring server can query the devices
- One switch alone returns **573 monitored items** (CPU, memory, interface status and traffic, temperature, and more)
- A controlled link-down test produced a detected, then resolved, problem with timestamps ([INC-002](incidents/INC-002-interface-down-thor-gi1-0-7.md))
- A real monitoring-found fault: a host firewall silently dropping ping ([INC-001](incidents/INC-001-pve01-icmp-blocked.md))
- Nine documented troubleshooting cases, listed below

## Architecture

![Network topology](docs/topology.png)

The diagram shows the whole lab. The monitoring lab is **mon01** (inside pve01) and everything it watches.

| Device | Role | Management IP | Monitored by |
|---|---|---|---|
| Odin | Cisco 2911, routing, NAT, DHCP | 10.10.10.1 | SNMPv3 |
| Loki | Cisco 2960, distribution switch | 10.10.10.3 | SNMPv3 |
| THOR | Cisco 2960, access switch | 10.10.10.2 | SNMPv3 |
| pve01 | Proxmox VE hypervisor | 10.10.10.10 | ICMP ping |
| mon01 | Zabbix server (VM on pve01) | 10.10.10.21 | n/a |

Everything lives in VLAN 10 (Management, 10.10.10.0/27). Subnets are /27 because the lab needs a handful of hosts per VLAN.

## Tech stack

| Layer | Choice |
|---|---|
| Monitoring | Zabbix 7.0.32 LTS (server, web frontend, MySQL, Apache) |
| Server OS | Ubuntu Server 24.04 LTS, VM on Proxmox VE |
| Device polling | SNMPv3 authPriv (SHA, AES-128) using the `Cisco IOS by SNMP` template |
| Host checks | `ICMP Ping` template |
| Alerting | Zabbix trigger action to a Discord webhook |
| Devices | Cisco 2911 router, 2 x Cisco 2960 switches |

## What I built

1. **Monitoring server.** Created the mon01 VM on Proxmox, installed Ubuntu Server, then Zabbix with MySQL and Apache. Imported the database schema and set the frontend up in the browser.
2. **SNMPv3 on the Cisco gear.** Created a read-only SNMPv3 view, group, and user on each device, with an ACL that permits only mon01. Verified each device with `snmpwalk` from mon01 before adding it to Zabbix. See [configs/cisco-snmpv3.txt](configs/cisco-snmpv3.txt).
3. **Hosts and templates.** Added each device in Zabbix with its SNMPv3 settings and the Cisco template. Added pve01 with an ICMP-only template.
4. **Discovery.** Ran interface discovery so each switch port gets its own status and traffic items.
5. **Alerting.** Imported the Zabbix Discord media type, defined the required `{$ZABBIX.URL}` global macro, and created a trigger action that sends problems and recoveries to a Discord channel. See [configs/zabbix-setup.md](configs/zabbix-setup.md).
6. **Failure testing.** Shut down a live switch port, watched Zabbix raise and clear the problem, and wrote it up.

## Evidence

**THOR in Zabbix: 573 items collected over SNMPv3**

![THOR latest data filter](images/02-thor-latest-data-filter.png)

**CPU, memory, and ICMP checks on THOR**

![THOR latest data items](images/03-thor-latest-data-items.png)

**Interface down and recovered: Gi1/0/7 (Problems page, resolved)**

![THOR Gi1/0/7 link down, resolved](images/04-thor-gi1-0-7-link-down-resolved.png)

Some screenshots are left out on purpose because they contain credentials, a webhook URL, or device identifiers. Their results are described in the text and in the incident reports instead.

## Incident reports

| ID | Title | Type |
|---|---|---|
| [INC-001](incidents/INC-001-pve01-icmp-blocked.md) | pve01 reported down because the host firewall dropped ICMP | Real fault found by monitoring |
| [INC-002](incidents/INC-002-interface-down-thor-gi1-0-7.md) | Interface down on THOR Gi1/0/7 | Controlled test |

## Troubleshooting log

Every one of these came up during the build.

| # | Symptom | Root cause | Fix |
|---|---|---|---|
| 1 | Zabbix ping to pve01 showed Down, 100% loss, while the dashboard worked | Proxmox firewall allowed only TCP 8006 and 22, not ICMP | Added an ICMP accept rule scoped to the Management subnet |
| 2 | `snmpwalk` timed out against THOR | SNMP user pointed at group `MONGROUP`, but the group was created as `MONgroup`. IOS group names are case-sensitive | Recreated the group with matching capitalization |
| 3 | Zabbix error `Cannot connect to "127.0.0.1:161": Unknown user name` | The SNMP interface IP was left at the default 127.0.0.1, so Zabbix queried itself | Set the interface to the switch's real address |
| 4 | `snmpwalk` error: passphrase below the minimum length | `$` and `!` in the passwords were expanded by the Linux shell (`$KING` became empty, `!!!` re-ran history) | Used letters and numbers only, in single quotes |
| 5 | Loki unreachable by SNMP although ping, ACL, and group were correct | `show snmp` on the switch showed 22 packets in and 18 encoding errors, meaning a credential mismatch | Deleted and recreated the SNMP user with the same passwords used by `snmpwalk` |
| 6 | MySQL import failed with `ERROR 1419 ... SUPER privilege and binary logging is enabled` | Zabbix's schema creates triggers, which MySQL refuses while binary logging is on | Temporarily set `log_bin_trust_function_creators = 1`, dropped and recreated the database, re-imported, then reset it to 0 |
| 7 | Shutting down an unused port produced no alert | A port that is already down never changes state, and new interfaces are discovered only about once an hour | Used a live link and ran **Execute now** on the discovery rule |
| 8 | Discord notification failed with `URL value "{$ZABBIX.URL}" must contain a schema` | The Discord media type needs a global macro `{$ZABBIX.URL}` that doesn't exist by default | Defined it as `http://10.10.10.21/zabbix` and enabled the media type |
| 9 | Media type **Test** button failed with `Incorrect "event_source" parameter: {EVENT.SOURCE}` | The Test dialog does not expand macros | Tested with a real event and the **Action log** instead |

## Security notes

- SNMPv3 with `authPriv`, so credentials and data are encrypted. No community strings.
- An ACL on each device allows SNMP from the monitoring server only.
- The Discord webhook URL is stored only in Zabbix and a password manager, never in this repository.
- Passwords, hashes, webhook URLs, serial numbers, and SNMP engine IDs are removed from everything published here.

## Limitations and next steps

- The SNMP view currently exposes the full `iso` tree read-only. A narrower view would follow least privilege more closely.
- Add NTP on all devices and mon01 so Zabbix and device logs share one time source.
- Add syslog collection, and an agent on pve01 for CPU, memory, and disk metrics.
- Set interface descriptions so alerts read `Gi1/0/7(LAB TEST LINK)` instead of an empty `Gi1/0/7()`.
- Measure detection time precisely (command time to alert time) in the next test.
- Move inter-VLAN filtering to a stateful OPNsense firewall.

## Skills demonstrated

SNMPv3 configuration and verification on Cisco IOS, Zabbix deployment and templating, interface discovery, alert and recovery workflows, incident documentation, Linux administration (Ubuntu, MySQL, Apache), host firewall troubleshooting, and structured root-cause analysis.

## Repository layout

```
README.md       this file
docs/           topology diagram (PNG and editable SVG)
images/         screenshots (sensitive details removed)
incidents/      incident reports
configs/        sanitized configuration snippets (placeholders only)
```
