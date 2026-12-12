# Asset and port discovery with Nmap

Run from the engineering workstation, which sits on the process network. Nmap was installed from the Ubuntu package manager.

## 1. Gentle host discovery first

A ping/ARP sweep finds live hosts without touching their services, which is the safe way to start on an ICS network.

```bash
sudo nmap -sn 192.168.95.0/24 -oN ics_hosts.txt   # process network
sudo nmap -sn 192.168.90.0/24 -oN dmz_hosts.txt   # DMZ
# Leave out 172.18.x.x: that network only runs the lab.
```

## 2. Targeted, throttled port scans: one host at a time

PLCs can freeze under heavy scanning, so throttle hard and scan an explicit port list (a default scan skips 502). Never use `-A`, `-O`, `--script` or aggressive version detection against a PLC.

```bash
# ICS ports: 102 (S7), 502 (Modbus), 2404 (IEC-104), 20000 (DNP3), 44818 (EtherNet/IP), plus web/management ports
PORTS=22,80,102,443,502,2404,5000,6080,8080,20000,44818

# PLC, the most fragile device: slow timing, connect scan, scan delay
sudo nmap -sT -T2 --scan-delay 500ms --max-retries 1 -p $PORTS 192.168.95.2 -oN scan_plc.txt

# Other hosts, one at a time
sudo nmap -sT -T2 --scan-delay 300ms -p $PORTS 192.168.95.45  -oN scan_sim.txt
sudo nmap -sT -T2 --scan-delay 300ms -p $PORTS 192.168.90.107 -oN scan_hmi.txt
sudo nmap -sT -T2 --scan-delay 300ms -p $PORTS 192.168.95.200 -oN scan_router.txt

# Follow-ups
sudo nmap -sT -T2 --scan-delay 300ms -p 502 192.168.95.10-15 -oN scan_field_devices.txt
sudo nmap -sT -T2 --scan-delay 300ms -p 3306,8080 192.168.90.107 -oN scan_hmi_extra.txt
sudo nmap -sT -T2 --scan-delay 300ms -p 53,5000,8080 192.168.90.200 -oN scan_router_dmz.txt
sudo nmap -sT -T2 -p 22,5900,6080 192.168.95.5 -oN scan_ews.txt
```

**Why these flags:** `-sT` is a full TCP connect (predictable on fragile stacks), `-T2` is polite timing, `--scan-delay` spaces the probes out, and an explicit `-p` tests the ICS ports a default scan ignores.

## Results

| Host | Identity | Open ports | Notes |
|---|---|---|---|
| 192.168.95.2 | PLC (OpenPLC) | 502, 8080 | 102, 20000, 44818 closed; the PLC stayed stable during the scan |
| 192.168.95.10–.15 | 6 simulated field devices | 502 each | Share one MAC with the simulation |
| 192.168.95.45 | Process simulation | 80 | 3D plant visualisation |
| 192.168.95.5 | Engineering workstation | 5900 (VNC), 6080 (noVNC) | Second interface on the lab admin network |
| 192.168.95.200 / 192.168.90.200 | Router / firewall / IDS | 5000, 53 | Management UI reachable from both zones |
| 192.168.90.107 | HMI (ScadaLTS) | 8080 | MySQL 3306 closed to the network |
| 192.168.95.1 / 192.168.90.1 | Docker network gateways | — | Lab plumbing, not a plant asset |

![Port scan of the PLC](../screenshots/02-plc-port-scan.jpg)
