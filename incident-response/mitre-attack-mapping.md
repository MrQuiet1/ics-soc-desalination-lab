# MITRE ATT&CK for ICS mapping

| Scenario | Technique(s) | Tactic | SOC outcome |
|---|---|---|---|
| 1: Unplanned Modbus write | T1692.001 Unauthorized Command Message (formerly T0855); T0836 Modify Parameter | Impair Process Control | Detected (Zeek 100105 + change log; Suricata silent) |
| 2: Default-credential login | T1694.001 Default Credentials (formerly T0812); T0859 Valid Accounts | Lateral Movement / Persistence | Prevented (defaults changed); detected only by manual log review |
| 3: PLC program change from the engineering workstation | T0843.001 Program Download: Download All; T0889 Modify Program | Lateral Movement / Persistence | Missed by Suricata (blind spot); detected by Wazuh; recovered in 53 s |
| 4: Rogue DMZ device → PLC 502 | T0864 Transient Cyber Asset; T0846 Remote System Discovery | Initial Access / Discovery | Prevented (firewall) and detected (sid 1000003, Wazuh 100221) |

Source: [MITRE ATT&CK for ICS](https://attack.mitre.org/matrices/ics/).
