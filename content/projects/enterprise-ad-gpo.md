---
title: "Active Directory Access Control and Group Policy"
date: 2026-03-23
weight: 6
summary: "Groups, a locked down file share and Group Policy from my sys admin class."
tags: ["Active Directory", "Windows Server", "GPO"]
ShowToc: false
---

A lab from my sys admin class. I made OUs for Developers, Sales and Admins and set up a Sales file share with nested groups. Sales gets full control, Developers can only read and everyone else is denied, even the admins group.

I also used Group Policy to require Ctrl+Alt+Del, limit who can shut a machine down and run a logon script for admins only.

[Repo](https://github.com/SahibGill386/Enterprise-AD-Access-Control-GPO)
