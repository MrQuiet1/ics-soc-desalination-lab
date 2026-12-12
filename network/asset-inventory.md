# OT asset inventory (scan of 1 Dec 2026)

| # | Device | IP address | Purdue level | Function | Open ports | Ranked vulnerabilities |
|---|---|---|---|---|---|---|
| 1 | PLC (OpenPLC, program "Chemical Reactor") | 192.168.95.2 | Level 1 | Runs the control logic; polls the field devices | 502, 8080 | **High:** unauthenticated cleartext Modbus; web UI reachable from the whole process zone. *(Default password: fixed.)* |
| 2 | Field devices ×6 (Feed 1, Feed 2, Purge, Product, Tank, Analyzer) | 192.168.95.10–.15 | Level 0 | Simulated valves and sensors | 502 | **High:** accept Modbus commands from any host on the process network |
| 3 | Process simulation | 192.168.95.45 | Level 0 | 3D chemical process model | 80 | Low: lab component |
| 4 | Engineering workstation | 192.168.95.5 (+ lab admin interface) | Level 3 ⚠ placed on the Level 1 network | Programs the PLC, configures the HMI | 5900 (VNC), 6080 (noVNC) | **High:** dual-homed (internet bypasses the firewall); unmonitored intra-zone path to the PLC; remote desktop exposed. *(Default password: fixed.)* |
| 5 | HMI (ScadaLTS) | 192.168.90.107 | Level 2 ⚠ placed in the DMZ | Operator monitoring and setpoints | 8080 | **High:** hidden "beacon" program found on 5 Dec, able to write PLC coils and registers on command. **Medium:** cleartext Modbus to the PLC; as a Level 2 device in the DMZ it needs a direct DMZ → PLC conduit. *(Default password: fixed; database 3306 closed.)* |
| 6 | Router / firewall + Suricata IDS | 192.168.95.200 / 192.168.90.200 | Level 3.5 (conduit) | Zone firewall, IDS, DNS | 5000 (mgmt), 53 | **Medium:** management UI reachable from both zones; login page shows default credentials; IDS blind to intra-zone traffic. *(Default password: fixed.)* |
| 7 | Wazuh SIEM manager (added 3 Dec) | 192.168.90.20 | Level 3 (security operations) | Central log collection and alerting | 1514, 1515, 55000, 5601 | Medium: dashboard keeps its lab default password (reachable only inside the VM) |
| 8 | Zeek network sensor (added 3 Dec) | 192.168.90.30 | Level 3 (security monitoring) | Passive traffic analysis → Wazuh | none | Low: the traffic mirror must be re-enabled after each restart |

**Positive finding:** the PLC already had S7 (102), DNP3 (20000) and EtherNet/IP (44818) disabled, and the scan confirmed those ports closed. Only Modbus/TCP, which the HMI needs, is enabled.

**Architectural misplacement:** the HMI (Level 2) sits in the DMZ and the engineering workstation (a Level 3 asset) sits on the process network next to the PLC. The roadmap moves the HMI into the control zone and removes the workstation's second interface.
