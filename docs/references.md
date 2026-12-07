# References

Consult current vendor documentation for supported platforms, pricing and exact menu names. These references inform the proposed rebuild; they do not prove the original lab configuration or its results.

- [Windows Security Events event sets for Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/windows-security-event-id-reference) — event selection and destination tables.
- [Connect Windows agent-based sources to Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/connect-services-windows-based) — connector and Azure Arc prerequisites.
- [SecurityEvent table reference](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityevent) — columns for KQL.
- [Create scheduled Sentinel analytics rules](https://learn.microsoft.com/en-us/azure/sentinel/create-analytics-rules?tabs=azure-portal) — rule query and scheduling requirements.
- [Windows event 4625](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4625) — failed logon details.
- [Audit Logon policy](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/audit-logon) — success and failure auditing.
- [Splunk Windows Event Log monitoring](https://help.splunk.com/en/data-management/onboard-data-to-splunk-enterprise/get-data-in/10.4/get-windows-data/monitor-windows-event-log-data-with-splunk-enterprise) — Windows input and permissions.
- [Install a Windows Universal Forwarder](https://help.splunk.com/en/data-management/get-data-in/forward-data-with-universal-forwarders/10.2/install-the-universal-forwarder/install-a-windows-universal-forwarder) — forwarder setup.
- [Enable a Splunk receiver](https://help.splunk.com/en/data-management/onboard-data-to-splunk-enterprise/universal-forwarder-manual/10.4/configure-the-universal-forwarder/enable-a-receiver-for-splunk-enterprise) — receiver setup and conventional port.
- [MITRE ATT&CK T1110: Brute Force](https://attack.mitre.org/techniques/T1110/) — behavior definition and sub-techniques.
- [MITRE ATT&CK T1078: Valid Accounts](https://attack.mitre.org/techniques/T1078/) — valid account abuse context.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — one input to risk prioritization.
