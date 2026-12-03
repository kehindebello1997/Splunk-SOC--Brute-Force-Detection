# Splunk SOC Brute Force Detection

Hands-on personal lab using Splunk Enterprise and real Windows Security Event ID 4625 logs, with a separate synthetic detection test.

## Workflow
1. Collect Windows Security logs.
2. Investigate failed logons, source addresses, subject and target accounts, and timestamps.
3. Detect five or more failures per host in a fixed five-minute bucket.
4. Test the detection using six synthetic events.
5. Build a five-panel dashboard and configure a scheduled alert.

## Results
14 real failed logons were observed in the seven-day search ending December 3, 2026. No fixed five-minute bucket met the threshold of five. The synthetic test returned one matching bucket. External brute force and compromise were not established.

## Files
- incident-report.md: investigation findings
- detection-query.spl: real-log detection
- simulation-test.spl: synthetic test (does not index events)
- dashboard-queries.spl: dashboard searches, run separately
- screenshots/: add sanitized evidence before publishing

## Limitations and next steps
Fixed buckets can miss bursts crossing boundaries; host-level grouping can combine unrelated accounts. The scheduled alert was configured but firing has not been validated end to end. Verify a five-minute schedule and matching search window, account extraction, dashboard time filters, and alert delivery. Consider ingestion delay and correlation with Event ID 4624. Do not publish personal identifiers or raw sensitive logs.
