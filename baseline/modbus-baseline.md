# Normal Modbus traffic baseline

To spot something abnormal, you first need to know what normal looks like.

## Capture

HMI ↔ PLC traffic crosses the zones, so it passes through the router container (the engineering workstation cannot see it).

```bash
# From the Ubuntu host: capture Modbus on the router while the HMI is open and polling
docker exec router tcpdump -i any -n 'tcp port 502' -w /tmp/modbus_baseline.pcap
# Stop it cleanly (Ctrl-C only closes the client when docker exec runs without -t):
docker exec router sh -c 'pkill -INT tcpdump'
docker cp router:/tmp/modbus_baseline.pcap ./modbus_baseline.pcap
```

Capture of 3 Dec 2026: 288 s, 2,662 frames. With `-i any` each packet is recorded twice (once per router interface), which Wireshark labels "TCP Retransmission / Dup ACK". That is a capture artefact, not a network fault.

## Wireshark display filters

| Goal | Filter |
|---|---|
| All Modbus | `modbus` (or `mbtcp`) |
| Reads (polling) | `modbus.func_code == 3` |
| Writes (commands) | `modbus.func_code == 6 \|\| modbus.func_code == 16` |
| Diagnostics / exceptions | `modbus.func_code == 8 \|\| modbus.exception_code` |
| Who talks to whom | *Statistics → Conversations* and *Statistics → Endpoints* |

## What normal looks like

- **One client, one server.** The HMI (192.168.90.107) polls the PLC (192.168.95.2:502, unit 1) over one long-lived TCP session. No other host spoke Modbus across the router.
- **A fixed three-step poll cycle every 2.0 s:** FC1 Read Coils (0–40) → FC4 Read Input Registers (100–112, live process values) → FC3 Read Holding Registers (10–13, manual setpoints). 145 cycles, every request answered, 0 exceptions.
- **Writes only from operators.** 9 × FC6 Write Single Register, all to register 13 (ProductManualSP), only when an operator pressed *Set*. No FC16, FC5/FC15 or FC8.
- **Cleartext, no authentication.** Register values and every written value are readable in the packets. Anyone who can see or reach port 502 can learn the setpoints and forge writes.

![Modbus poll cycle in Wireshark](../screenshots/03-modbus-poll-cycle.jpg)

This baseline is what the [custom Suricata rules](../detection/suricata-rules.md) are built on: only the HMI should ever talk Modbus, and coil writes never happen in normal operation.
