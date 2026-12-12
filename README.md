# ICS SOC for a Desalination Plant (Lab Project)

> A three-person security operations centre for the chemical treatment unit of a **simulated** water desalination plant.
> University lab project (CECY412 ICS Security), built on [GRFICSv3](https://github.com/Fortiphyd/GRFICSv3).
> **The plant is fictional, and no real facility was involved.**

## The scenario

GC Desalination Plant supplies drinking water to a coastal city. An audit of its chemical treatment unit found:

- **A flat network.** The only firewall rule was a temporary "allow all", so any office PC could reach the PLC on Modbus port 502.
- **Cleartext, unauthenticated Modbus.** Anyone who could reach the PLC could read setpoints and move valves.
- **Default passwords** on the PLC, HMI, firewall and engineering workstation.
- **No monitoring.** The IDS had 0 custom rules and 0 alerts, and there were no central logs.

Over the project we acted as the plant's SOC. We secured the network, built ICS-aware detection, ran four blind incident drills and assessed the plant against the **NCA OTCC-1:2022** controls at criticality level L1.

## Architecture

**Before:** a single flat network with an allow-all firewall between the DMZ and the process zone.

**After:** IEC 62443 zones and conduits, with default deny between them:

```mermaid
flowchart LR
  subgraph DMZ["DMZ zone · 192.168.90.0/24"]
    HMI["HMI (ScadaLTS)"]
    SIEM["Wazuh SIEM"]
    ZEEK["Zeek sensor (traffic mirror)"]
  end
  subgraph ICS["Process zone · 192.168.95.0/24"]
    PLC["PLC (OpenPLC)"]
    EWS["Engineering workstation"]
    FD["6 field devices"]
  end
  HMI -->|"Modbus TCP 502"| PLC
  EWS -->|"TCP 8080"| HMI
  EWS -->|"agent TCP 1514-1515"| SIEM
  PLC --- FD
  EWS -.-|"same subnet: never crosses the firewall"| PLC
```

The firewall (with Suricata) sits between the zones and allows only the three conduits drawn above. All other cross-zone traffic is dropped and logged.

## What we built

| Control | What we did | Details |
|---|---|---|
| Segmentation | Replaced the allow-all rule with 6 least-privilege rules; only 3 conduits cross zones | [firewall-rules.md](network/firewall-rules.md) |
| Credential hygiene | Replaced default passwords on the PLC, HMI, firewall and engineering workstation | [Report §1.A.3](docs/ICS_SOC_Lab_Report_public.pdf) |
| PLC hardening | Confirmed only Modbus/TCP is enabled (S7, DNP3 and EtherNet/IP are off) | [asset-inventory.md](network/asset-inventory.md) |
| Asset discovery | Gentle, throttled Nmap scans of both zones, one host at a time | [nmap-scans.md](recon/nmap-scans.md) |
| Modbus baseline | Captured and analysed normal HMI↔PLC traffic | [modbus-baseline.md](baseline/modbus-baseline.md) |
| Custom IDS rules | 9 Suricata rules scoped to our baseline, in three priority tiers | [suricata-custom.rules](detection/suricata-custom.rules) |
| SIEM | Wazuh with agents on the router, HMI and engineering workstation, plus a Zeek traffic mirror | [wazuh-zeek.md](detection/wazuh-zeek.md) |
| Backup and recovery | Hash-verified PLC program backup and two timed restores (≈ 1 min) | [Report §1.C.1](docs/ICS_SOC_Lab_Report_public.pdf) |

### Why custom rules?

The built-in "any Modbus write" rule fired **9 times on 9 normal operator writes** (9 alerts, none malicious), because it cannot tell the HMI from any other host. Our rules are scoped by source and tied to the baseline:

| Priority | Fires when |
|---|---|
| High | Any host other than the HMI connects to, or writes to, PLC port 502 |
| Medium | The HMI writes a coil (FC5/FC15), which never happens in normal operation |
| Low | The HMI writes a setpoint: a change event to check against the change log |

## Incident drills

Each drill was run unannounced by one member while the other two hunted for it.

| # | Scenario | Caught by | Outcome |
|---|---|---|---|
| 1 | Setpoint write to the PLC outside a change window | Zeek → Wazuh rule 100105, confirmed against the change log (Suricata silent) | Detected, no impact |
| 2 | Login with an old default password | HMI access log, read by hand | Blocked, but **no alert** |
| 3 | PLC program changed from the engineering workstation | Wazuh (upload, compile, start); **router IDS blind** | Restored in 53 s |
| 4 | Rogue "vendor laptop" probing PLC port 502 | Firewall drop + Suricata + Wazuh new-device alert | Blocked and detected |

Details and MITRE ATT&CK for ICS mapping: [incident-response/](incident-response/).

### An unplanned finding

The SIEM flagged the HMI looking up an unknown external domain about once a minute. Investigation found a hidden "beacon" program on the HMI. It starts with the HMI, tries to check in with an outside server, and is built to send Modbus writes from the HMI's trusted address. It never received a command. We added coil-write alerts and made its removal and an HMI rebuild the first roadmap item.

## Screenshots

| Firewall before | Firewall after |
|---|---|
| ![Allow-all rule](screenshots/01-firewall-before.jpg) | ![Least-privilege rules](screenshots/01-firewall-after.jpg) |
| **Router IDS: no alert for an EWS → PLC write** | **Zeek + Wazuh: the same write detected** |
| ![No Suricata alert](screenshots/07-ids-blind-spot-no-alert.jpg) | ![Zeek rule 100105](screenshots/06-zeek-100105-blind-spot.jpg) |
| **Incident 3: PLC upload, compile and start in Wazuh** | **Incident 4: rogue device and Suricata alerts in Wazuh** |
| ![Wazuh 100111-100113](screenshots/05-wazuh-scenario3-plc-upload.jpg) | ![Wazuh 100221 and 86601](screenshots/08-wazuh-rogue-device.jpg) |

More in [screenshots/](screenshots/) and the [report](docs/ICS_SOC_Lab_Report_public.pdf), Appendix D.

## Lessons learned

- **Every IDS has blind spots.** A router-based IDS never sees traffic inside a zone. The engineering-workstation attack showed up only in the SIEM.
- **Right source, wrong time.** A write from the real HMI becomes an incident only because the change log says it was not approved.
- **Blocked isn't detected.** New passwords stopped the login, but nothing alerted. Failed logins need a rule of their own.
- **Verify, don't assume.** A client tool reported "success" on a blocked connection. The firewall log was the real record.
- **Safety and availability first.** No containment step was allowed to stop the process or make it unsafe.

## Compliance

We assessed seven NCA OTCC-1:2022 subdomains from the Cybersecurity Defense domain (2-x) at criticality level L1. All seven are *Partially Implemented*, and each one lists the sub-controls that are met and not met, with a plan to close the gaps: [otcc-gap-assessment.md](compliance/otcc-gap-assessment.md).

## Repository layout

```
├── docs/ICS_SOC_Lab_Report_public.pdf   full report: management report, incident reports, appendices
├── network/
│   ├── asset-inventory.md               OT asset inventory and ranked vulnerabilities
│   └── firewall-rules.md                least-privilege ruleset and verification
├── recon/nmap-scans.md                  safe scanning commands and results
├── baseline/modbus-baseline.md          capture method, Wireshark filters, normal behaviour
├── detection/
│   ├── suricata-custom.rules            the 9 custom rules, as loaded
│   ├── suricata-rules.md                design, testing and limits
│   └── wazuh-zeek.md                    SIEM set-up, detections and gaps
├── incident-response/
│   ├── incident-reports.md              the four drills in brief
│   ├── mitre-attack-mapping.md          ATT&CK for ICS mapping
│   └── night-shift-playbook.md          one-page operator playbook
├── compliance/otcc-gap-assessment.md    NCA OTCC-1:2022 gap assessment
└── screenshots/                         selected evidence
```

## Reproducing the lab

The environment is [GRFICSv3](https://github.com/Fortiphyd/GRFICSv3) by Fortiphyd Logic, which runs as Docker containers on an Ubuntu VM (8 GB RAM, or about 12 GB with Wazuh).

```bash
mkdir ~/grfics && cd ~/grfics
curl -O https://raw.githubusercontent.com/Fortiphyd/GRFICSv3/main/docker-compose.yml
sed -i 's/eth0/ens33/g' docker-compose.yml   # use your VM's interface name
docker compose pull simulation plc hmi ews router
docker compose up -d simulation plc hmi ews router
```

> ⚠️ Only scan and test systems you own or are authorised to test. PLCs can freeze under aggressive scanning.

## Team

| Member | Role |
|---|---|
| Zayed Alenazi | Network Security Engineer: segmentation, firewall, hardening |
| Abdulrahman AlAli | SOC Analyst: Modbus baseline, IDS rules, SIEM |
| Osama Hussain | Incident & Compliance Lead: drills, recovery, OTCC assessment |

## Acknowledgements

- GRFICSv3 by Fortiphyd Logic, the open-source lab this project runs on.
- Our CECY412 instructor, for the project and for permission to share it.
- An AI assistant (Claude) was used to help understand concepts and organise the write-up. All lab work and results are the team's own.
