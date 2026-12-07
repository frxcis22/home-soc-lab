# Detection and triage

These are **proposed examples**, not recovered historical rules or validated deployment artifacts. Search results and field availability depend on your inputs, permissions and environment. Test before turning a query into a scheduled alert.

## 1. Confirm a single lab test

After one manually generated failed sign-in on the isolated Windows lab VM, first confirm 4625 locally. Then look for the corresponding event in each platform within the same time window.

**Sentinel / Log Analytics (Windows Security Events via AMA):**

```kusto
SecurityEvent
| where TimeGenerated > ago(24h)
| where EventID == 4625
| project TimeGenerated, Computer, TargetUserName, IpAddress, LogonType, Activity
| order by TimeGenerated desc
```

**Splunk:** choose a 24-hour search window and substitute your real lab index.

```spl
index=<your_lab_index> EventCode=4625
| table _time host EventCode Account_Name Source_Network_Address Logon_Type
| sort - _time
```

For Splunk, inspect an actual raw event and **Fields** first: `Account_Name`, `Source_Network_Address`, and `Logon_Type` vary by source format/add-on, so adjust names to your extracted fields. The example index token must be replaced. Both searches are read-only. Failure to return a row may mean no data, an incorrect index or table, time range, or missing/changed extraction—not necessarily malicious activity. A single 4625 does **not** prove brute force.

## 2. Example repeated-failure analytic

This example looks for at least five failures for an account on one computer in a fixed 15-minute bucket. It is a starting hypothesis for **MITRE ATT&CK T1110: Brute Force**, not proof of T1110 or a specific sub-technique. Ingestion delays, bucket boundaries, legitimate mistypes, service accounts, missing fields and lockout controls can affect results. A fixed bucket misses sequences straddling a boundary; tune the time model and schedule before relying on it.

**Sentinel scheduled-rule candidate:**

```kusto
SecurityEvent
| where TimeGenerated >= ago(15m)
| where EventID == 4625
| where isnotempty(TargetUserName)
| summarize FailureCount=count(), FirstSeen=min(TimeGenerated),
            TimeGenerated=max(TimeGenerated), SourceIPs=make_set(IpAddress, 10)
  by Computer, TargetUserName, WindowStart=bin(TimeGenerated, 15m)
| where FailureCount >= 5
| project TimeGenerated, WindowStart, FirstSeen, Computer, TargetUserName, FailureCount, SourceIPs
```

`TimeGenerated` in the output is the latest contributing event for Sentinel's scheduled-rule lookback. Start with a 15-minute query period and frequency only as an example; delayed ingestion and non-overlapping windows can miss events. Investigate overlapping windows, duplicate suppression and schedule settings as appropriate for the data and current Sentinel behavior. Keep account grouping explicit; a shared source IP alone may represent many users.

**Splunk candidate:** set the time picker to the past 15 minutes and replace the index token. Substitute your actual extracted target-account field for `Account_Name`; verify it is the *account for which logon failed*, not the subject account, and handle multi-value fields. If it cannot be reliably extracted, do not deploy the grouping as written.

```spl
index=<your_lab_index> EventCode=4625
| where isnotnull(Account_Name)
| bin _time span=15m
| stats count as FailureCount values(Source_Network_Address) as SourceIPs by _time host Account_Name
| where FailureCount >= 5
```

Use existing authorized events or a clearly labeled synthetic dataset to exercise the threshold. Do not repeatedly enter bad passwords to produce five real failures. Test missing fields, boundary times, delayed arrivals and legitimate activity before scheduling. Separate detections in Splunk and Sentinel may represent the same underlying Windows events; do not combine their counts as unique events.

## 3. Alert triage workflow

1. **Validate:** Is it a test or an actual event? Check source system, timestamps (UTC), affected host/account, matching event IDs and collection health. Capture only the minimum evidence needed.
2. **Add context:** Inspect logon type, reported source address, failure status, timing, asset criticality, account purpose and nearby 4624 events. A source address can be blank, local or misleading; a 4624 does not automatically establish a related compromise.
3. **Assess:** Is the pattern expected, a benign error, a test, or suspicious? Identify what is known and unknown. Check recent authorized changes and avoid claiming an attacker or impact without evidence.
4. **Respond:** For suspicious activity follow the lab's authorized response process: preserve relevant evidence, restrict exposure or disable the dedicated test account if appropriate, and document decisions. Avoid production containment without authorization.
5. **Close and improve:** Record disposition, evidence, actions and uncertainty in the [incident report](../templates/incident-report.md). Note false-positive causes and tune thresholds with a change record.

## ATT&CK mapping caveat

Repeated, suspicious authentication failures can be consistent with [T1110](https://attack.mitre.org/techniques/T1110/), but legitimate failures are common. A successful sign-in alone does not establish abuse of valid accounts ([T1078](https://attack.mitre.org/techniques/T1078/)). Mapping describes a detection hypothesis, not attribution or a confirmed incident.
