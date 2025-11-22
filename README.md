snort-nmap-detection

A simple IDS experiment using Snort to detect Nmap SYN scans between two VMs.

## Overview
This project demonstrates detecting Nmap SYN scans using Snort IDS.

## Two virtual machines were used:

Ubuntu: Snort installed and configured
Kali Linux: Running Nmap for scanning
Snort successfully generated an alert when a SYN scan was performed from Kali.

## Environment Setup
Ubuntu (Snort IDS)
Kali Linux (Nmap)
Network: Host-Only or same subnet to allow communication
Interface monitored: ens33


