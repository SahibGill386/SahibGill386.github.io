---
title: "Binary Analysis Tool"
date: 2026-11-16
weight: 4
summary: "A first look at a suspicious file without running it."
tags: ["Python", "FastAPI"]
ShowToc: false
---

You upload a file and it checks the real file type from the first bytes, pulls out readable strings and measures entropy. It never runs the file. It can also send the results to an LLM for a short summary.

I renamed a Linux program to report.pdf to test it and it got flagged, because the name said PDF and the bytes said program.

[Repo](https://github.com/SahibGill386/Binary-Analysis-Tool)
