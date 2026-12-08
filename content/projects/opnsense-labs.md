---
title: "OPNsense Network Security Labs"
date: 2026-11-15
weight: 3
summary: "Firewall zones and Suricata from my network security class."
tags: ["OPNsense", "Suricata", "Firewall"]
ShowToc: false
---

Labs from my network security class on an OPNsense firewall with a LAN, a DMZ and a WAN in VirtualBox.

So far I've written up the rules between zones and a Suricata lab that catches Nmap scans. In the Suricata one I got no alerts at first, because it was only watching the LAN and the firewall was dropping the scans before they got there. After I added the DMZ side, one scan gave me 51 alerts.

[Repo](https://github.com/SahibGill386/OPNsense-Network-Security-Labs)
