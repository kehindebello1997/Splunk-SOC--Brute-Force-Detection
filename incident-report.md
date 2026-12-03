# SOC Incident Investigation Report

Date: December 3, 2026
Tool: Splunk Enterprise
Source: Windows Security logs
Preliminary severity: Low

## Findings
- 14 Event ID 4625 events in the seven-day search ending December 3.
- Observed source values: 127.0.0.1 (loopback) and dash (not recorded).
- Inspected event: interactive logon (type 2), Local SYSTEM subject SID S-1-5-18, target name not recorded, target SID S-1-0-0, caller svchost.exe, status 0xC000006D and substatus 0xC0000380.
- No host/five-minute bucket met the threshold of five failures.
- Six synthetic events produced one matching bucket in a separate search.

## Assessment
Evidence suggests local authentication failures; exact cause remains unconfirmed. No external brute-force attack or account compromise was established. The inspected event is not proof that all events had the same cause.

## Recommendations
Validate the scheduled alert end to end, investigate authentication status and process context, correlate with successful logons (4624), and tune thresholds. Keep synthetic evidence separate from real logs.
