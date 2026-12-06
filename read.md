# Week 7 — Burp Suite Web Application Testing & VAPT Reporting

Program:DG Interns Hub — Cybersecurity Internship
Intern Name:AAYAT ANSARI
Module:Week 7 — Web Application Security Testing with Burp Suite
Submission Date:December 6, 2026

---

## 1. Objective & Overview

This folder contains all theoretical documentation, guided lab writeups, hands-on reconnaissance and exploitation artifacts, security cheat sheets, and formal Vulnerability Assessment & Penetration Testing (VAPT) deliverables for **Week 7**. The primary goal of this module was to master manual web application security testing using **Burp Suite Community Edition**, perform wordlist-driven endpoint discovery with **`ffuf` + SecLists**, and translate technical vulnerabilities into an executive-ready VAPT report.

---

## 2. Folder Structure

```text
DG Interns HUB/
└── Week 7/
    ├── Notes/                          # 8 separate files answering each theoretical question
    │   ├── Q1_Intercepting_Proxy_HTTPS.md
    │   ├── Q2_Burp_Modules_and_Limits.md
    │   ├── Q3_HTTP_In_Depth_Status_Codes.md
    │   ├── Q4_Recon_and_Mapping.md
    │   ├── Q5_Directory_Endpoint_Discovery.md
    │   ├── Q6_Intruder_Attack_Types.md
    │   ├── Q7_Broken_Access_Control_IDOR_MITRE.md
    │   └── Q8_Professional_Finding_Template.md
    ├── Writeups/                       # Individual walkthroughs for PortSwigger & TryHackMe labs
    │   ├── PortSwigger_Getting_Started_Burp_Suite.md
    │   ├── PortSwigger_Access_Control_Lab1.md
    │   ├── PortSwigger_Access_Control_Lab2.md
    │   ├── PortSwigger_Authentication_Lab1.md
    │   ├── PortSwigger_Authentication_Lab2.md
    │   ├── PortSwigger_File_Path_Traversal_Lab1.md
    │   ├── PortSwigger_OS_Command_Injection_Lab1.md
    │   └── TryHackMe_Burp_Suite_Repeater.md
    ├── Findings/                       # Recon logs, ffuf scan outputs, and Burp Suite captures
    │   ├── Task1_Setup_and_Interception.md
    │   ├── Task2_Recon_and_SiteMap.md
    │   ├── Task3_Vulnerability_Testing.md
    │   ├── Task4_Directory_Discovery.md
    │   └── Burp Screenshots/           # Screenshots of Proxy, Intercept, Repeater, Intruder, Site Map
    ├── VAPT Report/                    # Formal 12–15 page VAPT PDF report & 8–10 slide presentation
    │   ├── Week7_VAPT_Report.pdf
    │   └── Week7_VAPT_Presentation.pptx
    ├── Cheat Sheet/                    # HTTP Header & Status Code security reference table
    │   └── HTTP_Headers_Status_Codes_CheatSheet.md
    ├── Week7_Summary_Report.pdf        # Weekly work summary PDF
    ├── Week7_Summary_Presentation.pptx # Weekly work summary slide deck
    └── README.md                       # Structured overview of Week 7 work (this file)