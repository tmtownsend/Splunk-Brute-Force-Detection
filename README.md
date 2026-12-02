# Splunk SOC Home Lab – Project 2: Brute-Force Detection

## Project Overview

This project focuses on investigating failed Windows authentication attempts, identifying potential brute-force activity, and creating detection rules using Splunk Enterprise.

## Tools Used

- Splunk Enterprise
- Splunk Universal Forwarder
- Windows Security Event Logs
- PowerShell
- Windows Command Prompt
- Ubuntu Server
- VirtualBox

## Project Objectives

- Monitor Windows failed authentication events (Event ID 4625).
- Identify duplicate security events.
- Investigate source IP addresses and targeted accounts.
- Simulate failed authentication attempts.
- Develop a brute-force detection rule.
- Configure a scheduled security alert.
- Update the SOC monitoring dashboard.

## Investigation Results

During my investigation, I discovered duplicate security records that inflated failed login counts. I used SPL deduplication to identify unique events and investigated repeated Guest account authentication failures associated with my guest Wi-Fi network.

I successfully simulated failed authentication attempts and validated a detection rule that identifies five or more unique failed login attempts against the same account from the same source IP within ten minutes.

## Project Documentation

- [Investigation Report](Reports/Brute-Force-Investigation-Report.docx)
- [SPL Queries](SPL%20Queries/)
- [Investigation Screenshots](Screenshots/)

## Skills Developed

- SIEM monitoring
- Security event analysis
- SPL query development
- Authentication investigation
- Threat detection
- Alert configuration
- Incident documentation
- Technical troubleshooting

## Project Status

Detection logic successfully validated, scheduled alert configured, dashboard updated, and temporary test account removed.

Automated alert trigger verification and duplicate ingestion root cause investigation remain pending.

This project is part of my ongoing hands-on cybersecurity training focused on SOC operations and incident response.
