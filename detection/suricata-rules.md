# Custom Suricata rules: design and testing

The rules are in [suricata-custom.rules](suricata-custom.rules). They were pasted into the router's *Custom Suricata Rules* box, which writes them to `/etc/suricata/rules/local.rules` and reloads Suricata.

## Why the built-in rules were not enough

The router ships three built-in rule sets: `grfics_cyber_injects.rules`, `grfics_modbus.rules` and the Quickdraw SCADA set.

- **sid 9000001 ("Modbus Write Command Detected")** fires on every write from any source. In this plant the HMI writes legitimately, so on 3 Dec it fired 9 times on the 9 normal operator writes in our baseline capture: 9 alerts, none malicious. Nothing in the alert separates the HMI from a rogue host.
- **Quickdraw 1111006/1111007 ("Unauthorized Read/Write Request to a PLC")** can never fire in this lab. They alert only on sources outside `$MODBUS_CLIENT`, and the router sets `$MODBUS_CLIENT` to `$HOME_NET`, which covers every lab address.
- **None of the built-in rules** can tell the HMI from any other source, alerts when a new device opens a connection to port 502, or sees traffic that stays inside one zone.

## Three tiers

| Tier | sids | Fires when | Why |
|---|---|---|---|
| High | 1000001–1000003 | A host other than the HMI writes to PLC port 502, or opens a connection to it | The HMI is the only legitimate Modbus client |
| Medium (priority 2) | 1000008–1000009 | The HMI writes a coil (FC5/FC15) | The baseline has no coil writes at all, and coil 0 is the PLC's manual-mode flag |
| Low (priority 3) | 1000006–1000007 | The HMI writes a register (FC6/FC16) | The source is legitimate, but every write should match an approved change |
| — | 1000004–1000005 | FC8 diagnostics, or a burst of exception responses | Not used in normal operation; a sign of scanning or abuse |

## Test results

| Test | Action | Result |
|---|---|---|
| False positive | One HMI setpoint write with the rules loaded | ✅ Only low-priority sid 1000006 (plus built-in 9000001). sid 1000001 did not fire. |
| Rogue source | Temporary test device on the DMZ runs `nc -zv -w 3 192.168.95.2 502` | ✅ sid 1000003 fired 3 times (one per SYN); the firewall logged 3 DROPs. |
| False negative (blind spot) | From the engineering workstation, `mbpoll` reads PLC register 13 and writes the same value back | ✅ Expected miss: no Suricata alert, because the traffic never crosses the router. With the Zeek mirror on, Wazuh rule 100105 caught it. |
| Re-test after INC-001 fix | HMI restarted after the router, then one HMI write | ✅ sid 1000006 fired on each write; no false positives. |

**Not tested as true positives:** sids 1000002, 1000004, 1000005, 1000007, 1000008 and 1000009. No FC16, FC5/FC15, FC8 or exception traffic occurs in normal operation, so they never fired, but we did not switch manual mode on the running plant just to test them.

> Safer testing tip: when writing from the engineering workstation, always read the current value first and write the same value back.

## What the router IDS cannot see

| Blind spot | Lab coverage | Production fix |
|---|---|---|
| Engineering workstation ↔ PLC and all traffic inside 192.168.95.0/24 | Zeek mirror + Wazuh | Hardware TAP or SPAN port on the process switch |
| PLC ↔ field devices | Zeek mirror | TAP on the process switch |
| Traffic between DMZ hosts | Zeek mirror | DMZ-internal segmentation |
| The engineering workstation's internet traffic (dual-homed) | None | Remove the second interface |
| Host activity (logins, file changes) | Wazuh agents | Agents on every host |
| Sessions opened before Suricata started (INC-001) | Restart the HMI after the router | Enable mid-stream pickup |
| The PLC itself, encrypted traffic | None | Remaining gap |
