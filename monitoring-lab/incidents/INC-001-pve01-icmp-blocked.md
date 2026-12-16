# INC-001: pve01 reported down by monitoring (ICMP blocked by host firewall)

| Field | Detail |
|---|---|
| Type | Real fault, found by monitoring |
| Affected | pve01 (Proxmox host, 10.10.10.10) |
| Detected by | Zabbix `ICMP Ping` items on pve01 |
| Severity | Low. The hypervisor and VMs were running, only the ping check failed |
| Status | Resolved |

## Symptoms

- Zabbix showed **ICMP ping: Down (0)**, **ICMP loss: 100%**, and **ICMP response time: 0** for pve01.
- The Proxmox web dashboard (TCP 8006) and SSH (TCP 22) still worked from the Management subnet.
- A ping from the monitoring server (mon01) to 10.10.10.10 also failed.

## Timeline

| Step | Event |
|---|---|
| 1 | Proxmox host firewall enabled with two accept rules: TCP 8006 and TCP 22 from 10.10.10.0/27 |
| 2 | pve01 added to Zabbix with the ICMP Ping template |
| 3 | Zabbix items reported Down and 100% loss |
| 4 | Ping from mon01 confirmed the host was not answering ICMP |
| 5 | Firewall rules reviewed. No ICMP rule existed |
| 6 | Added an ACCEPT rule for ICMP from 10.10.10.0/27 |
| 7 | Zabbix reported Up (1), 0% loss, 0.13 ms response time |

Clock times were not recorded for this incident, so the table lists order only. The next incident (INC-002) records Zabbix timestamps.

## Root cause

The host firewall only permitted TCP 8006 and TCP 22. Proxmox drops everything else once the firewall is enabled, including ICMP echo requests, so the monitoring server could not ping the host even though it was healthy.

## Resolution

In Proxmox, **Datacenter > Firewall > Add**: direction `in`, action `ACCEPT`, protocol `icmp`, source `10.10.10.0/27`, enabled.

## Verification

From mon01, `ping 10.10.10.10` succeeded, and the Zabbix items returned to Up (1), 0% loss, 0.13 ms.

## Prevention and follow-up

- Include ICMP in the baseline firewall rules for any monitored host.
- Add a host to monitoring **before** turning its firewall on, so a blocking rule shows up immediately.
- Note for the future: the grey availability icon on pve01 is expected, since no Zabbix agent is installed. It only tracks agent checks.

## Evidence

Screenshots were not captured at the time of the incident.
