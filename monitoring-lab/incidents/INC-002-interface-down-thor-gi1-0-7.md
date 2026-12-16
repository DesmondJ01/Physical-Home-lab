# INC-002: Interface down on THOR Gi1/0/7 (controlled test)

| Field | Detail |
|---|---|
| Type | Planned failure test |
| Affected | THOR (Cisco 2960 access switch), port Gi1/0/7 |
| Detected by | Zabbix trigger from the `Cisco IOS by SNMP` template |
| Severity (Zabbix) | Average |
| Status | Resolved |

## Purpose

Prove that monitoring detects a real link failure, raises a problem, clears it on recovery, and notifies through the alert pipeline.

## Method

1. Confirmed Gi1/0/7 was up and had been discovered by Zabbix, so it had its own status items.
2. Ran `shutdown` on the port from the THOR CLI.
3. Watched **Monitoring > Problems** in Zabbix.
4. Ran `no shutdown` to restore the link.

## Timeline (as recorded by Zabbix)

| Time | Event |
|---|---|
| 12:36:16 | Problem raised: **Interface Gi1/0/7(): Link down** (severity Average) |
| 12:38:16 | Link restored. Problem **RESOLVED**, total duration **2 minutes** |
| 12:38:16 | A second event, **Ethernet has changed to lower speed than it was before** (severity Information), raised and resolved in the same second |

Times are as shown on the Zabbix Problems page. The exact moment the `shutdown` command was typed was not captured, so detection delay is not measured here.

## Observations

- The link-down problem appeared on its own and cleared on its own when the link came back, with no manual action in Zabbix.
- The extra "lower speed" event is consistent with the link renegotiating its speed as it came back up. It cleared immediately and needed no action.
- The problem name reads `Gi1/0/7()` with empty parentheses because the port had no description. A description would make the alert self-explanatory.

## Root cause

The port was administratively shut down on purpose as part of the test.

## Resolution

`no shutdown` on Gi1/0/7.

## Prevention and follow-up

- Give every port in use an interface description (for example `LAB TEST LINK`) so alerts say what is affected.
- Record the exact command time and alert time in the next test to calculate detection delay.
- Confirm the alert also reaches Discord on each test, and attach the Zabbix **Action log** entry as evidence.

## Evidence

![Problems page showing Gi1/0/7 link down, resolved](../images/04-thor-gi1-0-7-link-down-resolved.png)
