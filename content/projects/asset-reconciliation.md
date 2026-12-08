---
title: "Asset Reconciliation Script"
date: 2026-12-03
weight: 1
summary: "Compares what's on the network to what the inventory says and lists what doesn't match."
tags: ["Python", "Networking"]
ShowToc: false
---

A small Python script that compares the devices on a network to the asset inventory. It matches them by MAC address and sorts them into matched, renamed, undocumented and not seen.

I ran it on the ARP table from my own OPNsense firewall. The first try called every device renamed, because ARP doesn't have hostnames and the script was comparing a blank name to the real one. After I fixed that, all 5 ports I had written down matched and it flagged 1 I hadn't, which was VirtualBox's own router.

[Repo](https://github.com/SahibGill386/OT-Asset-Reconciliation)
