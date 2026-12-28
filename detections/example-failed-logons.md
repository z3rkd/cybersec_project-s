# Detection: Failed logon burst from one source (PLACEHOLDER / LAB DATA)

- **Status:** lab example — do not use in production
- **Author:** Arkady
- **Created:** 2026-11-27
- **Data source:** Windows Security events (Event ID 4625), placeholder lab table
- **Platform:** Microsoft Sentinel (KQL) and Splunk (SPL) versions below
- **MITRE ATT&CK:** T1110.001 / T1110.003 (brute force / password spraying)
- **Severity (lab):** medium

> **All host names, account names, and addresses below are fake lab values.** This is a teaching example for a portfolio, not a query from a real tenant.

## What it looks for

A single source IP generating many failed Windows logons across several accounts in a short window — the kind of burst you would triage as possible password spraying or a noisy misconfigured service.

## Query (KQL, placeholder table)

```kql
// PLACEHOLDER: table and field names are lab fiction.
// In a real Sentinel workspace you would typically use SecurityEvent
// and confirm EventID, Account, and IpAddress field names in your tenant.
LabSecurityEvent
| where TimeGenerated > ago(1h)
| where EventID == 4625
| where Computer has "lab-"
| summarize
    FailedLogons = count(),
    DistinctAccounts = dcount(Account),
    Accounts = make_set(Account, 20)
    by SrcIp = IpAddress, bin(TimeGenerated, 15m)
| where FailedLogons > 20 and DistinctAccounts > 5
| order by FailedLogons desc
```

## Query (Splunk SPL, placeholder index)

```spl
index=lab_windows sourcetype=WinEventLog:Security EventCode=4625
src_ip=10.10.0.0/16
| bin _time span=15m
| stats count as failed_logons, dc(Account_Name) as distinct_accounts, values(Account_Name) as accounts by src_ip, _time
| where failed_logons > 20 AND distinct_accounts > 5
| sort - failed_logons
```

## How to read a hit

- **True positive (lab story):** Many distinct accounts, same source, no matching change ticket, and a later success (4624) from that source would raise urgency.
- **False positives:** A service account retrying after a password rotation; a vulnerability scanner; a typo in a scripted login. Check whether `distinct_accounts` is actually one or two names, not five.
- **What to check next:** Any 4624 success from that source, whether the accounts share a department or are alphabetically sprayed, and whether the source is an expected jump host (in this lab, compare to `lab-jump01.example.test`).

## Tuning notes

The thresholds (`20` failures, `5` accounts, `15m`) are arbitrary lab numbers. In a real environment you would baseline normal failure rates first.

## Sample placeholder entities (not real)

| Role | Lab value |
| --- | --- |
| Source IP | `10.10.51.88` |
| Accounts | `jdoe.lab`, `asmith.lab`, `bjones.lab` |
| Hosts | `lab-dc01.example.test`, `lab-jump01.example.test` |

## References

- MITRE ATT&CK: [T1110 Brute Force](https://attack.mitre.org/techniques/T1110/)
- Template: `templates/detection.md`
