# Rebuild guide: proposed, not recovered

This is a practical path to recreate the capabilities described in the project summary. It is not a record of the original build. Menu names and product licensing can change; use the linked vendor documentation for your installed versions.

## 1. Define scope and guardrails

1. Use an Azure subscription you control, an isolated Windows Server VM (Azure-hosted is the simplest Sentinel path), and a separate supported system for Splunk Enterprise. A Windows Server on a private home hypervisor can be used with Azure Arc instead; check Arc/AMA OS support and connectivity first.
2. Confirm authorization, hardware capacity, product availability and licensing. Estimate Azure VM, storage, Log Analytics ingestion/retention, Sentinel and Splunk costs before provisioning. Set an Azure budget alert; a budget alert does **not** automatically cap charges. Stop/deallocate or remove disposable resources when finished, according to your own retention needs.
3. Restrict management access to your trusted network or an approved private access method. Do not expose RDP to the public internet. Use MFA for cloud administrators, unique credentials and least privilege. Do not share secrets in files or screenshots.
4. Record your actual scope privately: asset inventory, ownership, network boundaries, workspace region, intended collection window and an expected budget. Take a clean VM snapshot where appropriate and apply security updates.

**Checkpoint:** the lab assets and account are authorized, isolated, patched, and reachable only through the management method you chose.

## 2. Prepare Windows security auditing

1. On the dedicated lab VM, open **Event Viewer → Windows Logs → Security** and confirm the log exists. Check the system clock and timezone; use UTC when comparing systems.
2. In an elevated command prompt, inspect `auditpol /get /subcategory:"Logon"`. If failure auditing is not enabled, configure **Advanced Audit Policy Configuration → Logon/Logoff → Audit Logon** to audit success and failure, according to the Windows edition and policy applicable to your VM. Domain Group Policy may override a local setting; confirm effective policy with `auditpol`.
3. Create or use a dedicated low-privilege test account. Check its lockout policy first. Make **one** manual incorrect password attempt at the local lab VM sign-in screen, then sign in normally. Do not test a real user's account or use a password list.
4. In Event Viewer filter Security for **4625** (failed logon) and **4624** (successful logon); inspect event timestamp, target account, computer, logon type and source fields. The successful login can be unrelated; confirm account and time. Avoid writing actual credentials in notes.

**Checkpoint:** a relevant 4625 appears on the machine where the attempt occurred. If not, inspect effective audit policy, the correct machine and time window before troubleshooting a SIEM.

## 3. Connect Windows events to Sentinel

1. In Azure, create a Log Analytics workspace in a supported region, then enable Microsoft Sentinel on that workspace. Assign only the roles needed for workspace, connector and VM administration.
2. In Sentinel **Content hub**, install the **Windows Security Events** solution. Open its **Windows Security Events via AMA** data connector and follow its prerequisite and DCR setup prompts. On an Azure VM, associate the DCR with that VM and deploy/enable the Azure Monitor Agent extension when prompted. For an on-premises Windows Server, onboard it to Azure Arc first, then use the Arc-enabled machine as the DCR resource.
3. In the connector DCR choose an event set that includes 4624 and 4625 (verify using Microsoft's event-set reference), or a custom filter for those events. Record what was selected and avoid unnecessary ingestion. The DCR must target the correct VM and workspace.
4. Allow time for ingestion. In the workspace **Logs**, select a time range that includes the test and run:

```kusto
SecurityEvent
| where TimeGenerated > ago(24h)
| where EventID in (4624, 4625)
| project TimeGenerated, Computer, EventID, TargetUserName, IpAddress, LogonType
| order by TimeGenerated desc
```

5. Match the VM, event ID and timestamp to Event Viewer. Data in `SecurityEvent` is expected for this connector; generic Windows event collection may use `Event`, and Windows Forwarded Events can use `WindowsEvent`. Those tables have different schemas, so adapt queries instead of assuming they are interchangeable.

**If missing:** confirm the VM is running, effective audit policy generated the event, agent extension is healthy, DCR is associated with the correct machine, event selection includes the ID, workspace/region is correct, network endpoints are reachable, and enough ingestion time has passed. Check the connector and agent health in the Azure portal.

## 4. Connect Windows events to Splunk

1. Install a licensed or trial Splunk Enterprise instance on the chosen collector, following its setup guidance. In Splunk Web, create a dedicated index for lab Windows events. Keep the UI and receiver private and use least-privilege access.
2. On the Splunk receiver, select **Settings → Forwarding and receiving → Configure receiving** and enable a receiver port (commonly 9997). Permit the port only from the lab VM. Follow current Splunk guidance for TLS and forwarder/receiver compatibility; do not put passwords in command-line history or repository files.
3. Install a compatible **Splunk Universal Forwarder for Windows** on the lab VM. During setup configure its receiving host and port; use the approved secure transport settings for your deployment. If prompted for a service identity, ensure it can read the Windows Security log; default Windows restrictions apply. Do not broaden permissions beyond what the deployment requires.
4. Configure a local Windows Security event-log input through the supported Splunk interface or deployment configuration and send it to the lab index. Confirm the input is enabled and the forwarder is connected. Follow the linked Splunk Windows-event guide for your product version; local input settings belong on the Windows forwarder.
5. In Splunk Search & Reporting set the time picker to include the test. Search `index=<your_lab_index> EventCode=4625` after replacing the index token with your own index name. If `EventCode` is absent, inspect a raw event and extracted fields; the event data and field names depend on your add-ons and version. Match its host and timestamp to the Windows event.

**If missing:** check the forwarder service, Security log permissions, enabled input and selected index, receiver port and private firewall rules, forwarder destination/TLS, event extraction, and search time range. Start with the raw event rather than assuming any field extraction.

## 5. Create and test a detection

1. Start with the **single-event validation query** in [Detection and triage](detection-and-triage.md). Confirm it returns the one known lab failure in each product. A single 4625 is a connectivity/test signal, not evidence of an attack.
2. Test the repeated-failure query against only authorized existing or synthetic lab events; inspect field availability and set a threshold suitable for your environment. Five events in 15 minutes is an illustrative starting point, not a verified historical setting or universal rule. Don't create repeated failed logins to force a match; preserve lockout safety.
3. For Sentinel, create a scheduled analytics rule after validating the KQL. Select a supported run frequency and lookback (for example every 15 minutes with a 15-minute lookback), keep `TimeGenerated` in the output, set an appropriate severity and entity mapping if supported by returned fields, and enable incident creation. Scheduling and ingestion delay can affect coverage; test for gaps and duplicate alerts before relying on it. In Splunk, save the equivalent search as an alert and choose a schedule and trigger condition supported by your license.
4. Review expected signals and false positives; associate repeated suspicious failures with ATT&CK **T1110 — Brute Force** as a possible behavior, not an automatic diagnosis. Document exclusions and changes, and test again.

## 6. Investigate, prioritize and document

1. Open a generated lab alert or manually investigate the known 4625. Record the source, event time, affected asset/account, logon type and disposition. Check nearby successful logons only as contextual evidence; correlation alone does not prove compromise.
2. Review existing, authorized Nessus and OpenVAS reports; record scan date, coverage, finding, severity, affected lab asset and recommended fix. Follow [Vulnerability management](vulnerability-management.md), validate the finding, choose an owner and target date, and recheck the affected asset after remediation using an approved method.
3. Write a sanitized report using the [incident template](../templates/incident-report.md), distinguishing observed facts from assumptions and test activity. Do not invent historical incidents or vulnerability results.

## 7. Record new evidence and maintain

Capture redacted screenshots of configuration, the local test event, matching queries and a labeled test report. Record the date and what each proves; do not publish raw logs, credentials, personal data, internal IPs or subscription identifiers. Use the [maintenance checklist](maintenance-checklist.md) as a proposed schedule and mark tasks complete only when actually performed. If you measure event volume, state the tool, event source, time range, filtering and deduplication method; keep that new measurement separate from the historical self-reported 50,000+ figure.
