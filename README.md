# snort-nmap-detection
A simple IDS experiment using Snort to detect Nmap SYN scans between two VMs.

## Overview
This project demonstrates detecting Nmap SYN scans using Snort IDS.  
Two virtual machines were used:
- **Ubuntu**: Snort installed and configured
- **Kali Linux**: Running Nmap for scanning

Snort successfully generated an alert when a SYN scan was performed from Kali.

---

## Environment Setup
- **Ubuntu** (Snort IDS)
- **Kali Linux** (Nmap)
- **Network**: Host-Only or same subnet to allow communication
- **Interface monitored**: `ens33`
- **HOME_NET** defined in `snort.conf`: ipvar HOME_NET 192.168.93.0/24

---
## Snort Rule Used
File: `/etc/snort/rules/local.rules`

- Detects SYN scan packets from any host to HOME_NET
- Uses TCP flag S (SYN) to detect stealth scans
- Generates an alert in console or logs

---

## Running Snort

To start Snort in IDS mode monitoring the network interface:

sudo snort -i ens33 -A console -q -c /etc/snort/snort.conf


-i ens33 → interface to monitor

-A console → print alerts to terminal

-q → quiet mode (minimal output)

-c → specify configuration file

---
## Testing with Nmap

From the Kali Linux VM, run:

nmap -sS <Ubuntu_IP>

SYN scan (-sS) triggers the Snort rule

<Ubuntu_IP> should be the IP of the Snort VM

---

## snort rule 
alert tcp any any -> $HOME_NET any (msg:"Nmap SYN Scan Detected"; flags:S; sid:1000001; rev:1;) 
