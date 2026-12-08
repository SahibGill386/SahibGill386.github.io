---
title: "PHP2Shell Patch and Detection Lab"
date: 2026-11-16
weight: 2
summary: "Confirm, block, patch and detect a PHP bug in a small Docker lab."
tags: ["Docker", "Splunk", "Patching"]
ShowToc: false
---

A Docker lab for the two PHP bugs patched in October 2026. I started on an unpatched version, checked that it was exposed from the version number, added stopgaps for servers that can't patch yet, then patched it and checked again. I didn't run the exploit.

I also wrote a Splunk search for the two things it leaves in the logs, oversized uploads and PHP running out of memory. The first run only caught the uploads. PHP's errors weren't going to the log Splunk was reading. Once I fixed the logging, it caught both.

[Repo](https://github.com/SahibGill386/PHP2Shell-Patch-Detection-Lab)
