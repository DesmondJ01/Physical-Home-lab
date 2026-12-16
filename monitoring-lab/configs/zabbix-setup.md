# Zabbix 7.0 setup notes (sanitized)

Environment: Ubuntu Server 24.04 LTS VM, Zabbix 7.0 LTS, MySQL, Apache. Use the selector at zabbix.com/download for the exact repository and package commands for your version.

## Database

```sql
create database zabbix character set utf8mb4 collate utf8mb4_bin;
create user zabbix@localhost identified by '<DB_PASSWORD>';
grant all privileges on zabbix.* to zabbix@localhost;
set global log_bin_trust_function_creators = 1;   -- needed for the schema import
```

Import the schema, then turn the setting back off:

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | \
  mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
```

```sql
set global log_bin_trust_function_creators = 0;
```

Set `DBPassword=<DB_PASSWORD>` in `/etc/zabbix/zabbix_server.conf`, then enable and start the Zabbix server, agent, and Apache services.

## Adding a Cisco device (SNMPv3)

Data collection > Hosts > Create host:

| Field | Value |
|---|---|
| Host name | device hostname |
| Templates | `Cisco IOS by SNMP` |
| Host group | `Network Devices` |
| Interface | SNMP, the device's real IP, port 161, Connect to IP |
| SNMP version | SNMPv3 |
| Security name | `zbxmon` |
| Security level | authPriv |
| Auth protocol / passphrase | SHA1 / `<AUTH_PASSWORD>` |
| Privacy protocol / passphrase | AES128 / `<PRIV_PASSWORD>` |

Watch for the default interface IP of `127.0.0.1`. It must be changed to the device's address.

## Adding pve01 (ICMP only)

Template `ICMP Ping`, an interface with IP 10.10.10.10. The agent availability icon stays grey because no agent is installed. The ICMP items are what matter.

## Discord notifications

1. Import the built-in Discord media type and make sure it is **Enabled** (it imports disabled).
2. Create the global macro **Administration > Macros**: `{$ZABBIX.URL}` = `http://10.10.10.21/zabbix`.
3. Leave the media type's `discord_endpoint` parameter as `{ALERT.SENDTO}`.
4. On the Zabbix user's **Media** tab, add a Discord entry with the webhook URL in **Send to**. Keep the URL private.
5. Create a trigger action (**Alerts > Actions > Trigger actions**) that sends problems and recoveries to that user via Discord.
6. Check **Reports > Action log** for Sent or Failed, and click a failed row for the exact error.
