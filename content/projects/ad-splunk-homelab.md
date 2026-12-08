---
title: "Active Directory + Splunk Homelab"
date: 2026-03-06
weight: 5
summary: "A Windows domain with Splunk reading its Security log to catch failed logons."
tags: ["Splunk", "Active Directory", "Windows Server"]
ShowToc: false
---

I set up a Windows Server 2022 domain controller in VirtualBox and had Splunk read its Security log. Then I made a lot of failed logons against domain accounts and wrote a search on Event ID 4625, which is a failed logon, and put it on a dashboard.

[Repo](https://github.com/SahibGill386/Active-Directory-Splunk-Homelab)
