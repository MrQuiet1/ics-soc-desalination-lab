# Least-privilege firewall ruleset (IEC 62443 zones and conduits)

## Zone model

- **DMZ zone**, 192.168.90.0/24: HMI (ScadaLTS), Wazuh SIEM, Zeek sensor.
- **Process zone**, 192.168.95.0/24: PLC, engineering workstation (EWS), field devices, process simulation.
- **Conduits**: only three approved cross-zone flows. Everything else is denied by default.

## Before

One rule: `TEMP - allow all traffic for troubleshooting - DO NOT LEAVE IN PRODUCTION` (any → any, ACCEPT).

## After ("All Interfaces" section, final state)

| # | Source | Destination | Proto | Port | Action | Purpose |
|---|---|---|---|---|---|---|
| 1 | 192.168.90.107 (HMI) | 192.168.95.2 (PLC) | TCP | 502 | ALLOW | The only operational conduit: the HMI polls the PLC and sends operator setpoints |
| 2 | 192.168.95.5 (EWS) | 192.168.90.107 (HMI) | TCP | 8080 | ALLOW | Engineering access to configure the HMI |
| 3 | 192.168.95.5 (EWS) | 192.168.90.20 (Wazuh) | TCP | 1514–1515 | ALLOW | EWS Wazuh agent → SIEM (added 3 Dec) |
| 4 | 192.168.95.0/24 | 192.168.90.0/24 | ALL | — | DROP (logged) | Block all other process → DMZ traffic |
| 5 | 192.168.90.0/24 | 192.168.95.0/24 | ALL | — | DROP (logged) | No DMZ host other than the HMI can reach the PLC |
| 6 | 192.168.95.0/24 | 0.0.0.0/0 | ALL | — | DROP (logged) | The process zone has no internet access |

Rules are written by IP and subnet, not by interface, because the router's interface names change when the lab restarts (we saw LAN `eth0` become `eth1`). Specific ALLOWs come first and broad DROPs last.

**How the router enforces them:** return traffic of an allowed connection is accepted first (stateful), so no PLC → HMI rule is needed; traffic from the process subnet is allowed by default after the list, which is why rules 4 and 6 are needed; anything else unmatched is dropped and logged.

## Verification

| Test | Result |
|---|---|
| HMI values still update after Apply (HMI → PLC conduit) | ✅ Live values (pressure 2699.4 kPa, product valve 73.0 %) |
| EWS → HMI:8080 (`nc -zv`) | ✅ Connected (rule 2) |
| EWS → HMI:22 (`nc -zv`) | ✅ Timed out; 3 × DROP in the firewall log |
| DMZ test device → PLC:502 | ✅ Dropped; Suricata sid 1000003 fired |
| EWS → internet (`curl example.com`) | ❌ Still reachable: the EWS is dual-homed (finding below) |

## Findings and limits

- **Dual-homed EWS (High).** The EWS has a second interface on the lab admin network and routes internet traffic through it, around the plant firewall. In production it should have a single interface in the process zone.
- **Firewall management UI reachable from both zones (Medium).** The firewall filters traffic through the router, not to it. Bind the UI to a management network.
- **Login page shows the default credentials (Low).** Remove the hint.
- **Intra-zone blind spot.** EWS → PLC traffic stays inside 192.168.95.0/24 and never reaches the firewall, so it cannot be filtered there. This drove the SIEM and Zeek work and Incident #3.
