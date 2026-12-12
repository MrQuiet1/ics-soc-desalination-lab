# Wazuh SIEM + Zeek sensor

Suricata only sees traffic that crosses the router. A SIEM also collects the logs that hosts write about themselves (logins, file changes, alerts), and the Zeek sensor receives a mirrored copy of both plant networks, including engineering workstation → PLC traffic that Suricata never sees.

GRFICSv3 ships Wazuh 4.14 (manager at 192.168.90.20) and a Zeek sensor (192.168.90.30) as an optional Docker Compose profile. It needs about 4 GB of extra RAM.

## Set-up

1. Add a firewall rule so the engineering workstation's agent can reach the manager: `192.168.95.5 → 192.168.90.20 tcp 1514:1515`, above the DROP rules.
2. Start only the SIEM services: `docker compose --profile siem up -d wazuh zeek`.
3. Restart the router, HMI and engineering workstation so their agents connect.
4. Read `zeek/enable-mirror.sh` before running it, then `sudo ./zeek/enable-mirror.sh`. It creates a veth pair into the Zeek container and tc mirror filters on the plant VLAN interfaces. **The mirror is not persistent: re-run it after every reboot.**

| Agent | What it sends |
|---|---|
| router | Suricata alerts, ARP-monitor events (new or changed devices), DNS log |
| HMI (ScadaLTS) | Application and web-access logs, MySQL log |
| Engineering workstation | Real-time file-integrity monitoring of PLC project files on the Desktop |
| zeek | Modbus commands, HTTP requests (including PLC program uploads), Zeek notices |
| PLC | No agent: a remaining gap |

## Detections we relied on

| What it detects | Source | Wazuh rule | Used in |
|---|---|---|---|
| Suricata alerts, collected centrally | router | 86601 | Incident 4 |
| New device on a plant network | router (ARP) | 100221; 100222–100224 (ARP changes / spoofing) | Incident 4 |
| PLC project file modified / added / deleted on the EWS | EWS (FIM) | 100230 / 100231 / 100232 | Testing |
| PLC program uploaded, compiled, started/stopped, from any host | zeek | 100111 / 100112 / 100113 | Incident 3 |
| Modbus write to the PLC's manual-mode coil or registers (0, 10–13) | zeek | 100105 | Incident 1, blind-spot test |
| DNS query for an unexpected name | router (DNS) | 100211 | The HMI beacon finding |

## Test results

- **Agents:** router, HMI, engineering workstation and Zeek all Active.
- **Suricata → SIEM:** a DMZ test device triggered sid 1000003, which arrived in Wazuh as rule 86601. ✅
- **Blind spot covered:** the engineering workstation → PLC write that Suricata missed raised Zeek rule 100105 (level 12). ✅
- **File integrity:** appending a comment to the PLC project on the EWS raised rule 100230 within a second. ✅
- **New device:** a reused test IP raised 100222 ("MAC changed") instead of 100221, so the device was still caught, at higher severity.

![Zeek rule 100105 catches the write Suricata missed](../screenshots/06-zeek-100105-blind-spot.jpg)

## Remaining gaps

- No agent or log collection on the PLC.
- Failed HMI logins are collected but raise no alert (Incident 2). A custom rule for repeated `/login.htm?error` is the next step.
- Rule 100105 keys on the register, not the source, so a legitimate operator write raises it too.
- PLC uploads made from the VM host's browser never crossed the mirrored network and raised no alert.
- The Wazuh dashboard keeps its lab default password because the lab's scripts depend on it; acceptable only because it is reachable just inside the VM.
