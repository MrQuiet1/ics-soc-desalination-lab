# Incident drills (4 Dec 2026)

Each scenario was recreated safely with normal actions in the lab. The member running it logged the plan in the change log first and did not tell the other two when it would start; they had to find it through monitoring. Full reports with minute-by-minute timelines are in the [report](../docs/ICS_SOC_Lab_Report_public.pdf), Section 2.

---

## INC-2026-001: Modbus write outside a change window · Severity: High

**What happened:** an operator setpoint write (FC6, register 13) reached the PLC from the HMI when no change was approved. The firewall correctly allowed it, because the source was the authorised HMI.

**Detection:** Zeek rule 100105 in Wazuh (≈ 4–5 min to detect), confirmed against the change log: authorised source, unauthorised time. Suricata stayed silent: after a container restart it had attached to the long-lived HMI session mid-stream, so its flow-based rules never matched.

**Containment:** none needed: the written value equalled the approved setpoint and the process stayed stable. The HMI → PLC conduit was not blocked and the PLC was not stopped.

**Lessons:** only the change log could turn this into an incident. Restart the HMI after the router on every start-up (re-tested on 5 Dec: sid 1000006 then fired), log the written value, and raise the severity of writes outside approved change windows.

---

## INC-2026-002: Login with old default credentials · Severity: Medium

**What happened:** three login attempts to the HMI with the old vendor default password. The defaults had been changed during hardening, so all three failed.

**Detection:** no alert. The responders found the attempts about 10 minutes later by reading the HMI's own Tomcat access log (`POST /login.htm` → `/login.htm?error`).

**Lessons:** changing the defaults turned a potential compromise into a failed attempt, but detection depended on a person reading a log. Collect the HMI access log in Wazuh with a rule for repeated failures, add per-user accounts and account lockout. Every browser client appeared as the Docker gateway, so the attempt could not be traced to a person.

---

## INC-2026-003: PLC program changed from the engineering workstation · Severity: Critical

**What happened:** a modified PLC program (the approved program plus one comment line, safe by design) was uploaded from the engineering workstation without a change request.

**Detection:** **Suricata saw nothing**: both hosts are on the same subnet, so the traffic never crossed the router (the predicted blind spot). Wazuh, fed by the Zeek mirror, raised 100111 (upload), 100112 (compile) and 100113 (start) from 192.168.95.5. Time to detect ≈ 3.5 min.

**Containment and recovery:** the running program was compared with the backup (one comment line differed). The approved, hash-verified backup was re-uploaded and started: **restored in 53.40 s**, hash matching the backup.

**Lessons:** the SIEM closed the IDS blind spot. Make the mirror permanent (hardware TAP/SPAN), restrict who can program the PLC, require MFA on the engineering workstation, and extend file-integrity monitoring to every folder that can hold PLC programs.

---

## INC-2026-004: Rogue vendor device on the DMZ · Severity: High

**What happened:** a temporary container acting as a visiting vendor's laptop joined the DMZ with a new address and tried to connect to PLC port 502.

**Detection:** the firewall dropped every packet; Suricata sid 1000003 fired; Wazuh raised 100221 (new device) and 86601 (forwarded Suricata alerts) within about 2 minutes.

**Lessons:** defence in depth worked. The client tool reported a false "success", but a re-test and the firewall DROP log proved the connection never reached the PLC, so the firewall log is the record to trust. Add NAC / sticky-MAC on DMZ ports and segment inside the DMZ.

---

## Summary

| # | Detected? | By what | Recovery |
|---|---|---|---|
| 1 | Yes | Zeek 100105 + change log (Suricata silent) | None needed |
| 2 | Prevented; found only by manual log review | HMI access log | None needed |
| 3 | Missed by Suricata; detected by Wazuh | Zeek 100111/100112/100113 + change log | Program restored in 53 s |
| 4 | Yes | Firewall deny + sid 1000003 + Wazuh 100221 | Device removed |
