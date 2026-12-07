# Suggested SOC lab maintenance checklist

This is a **proposed routine** for a rebuilt lab, not proof that maintenance is currently happening. Adapt timing to how often the lab runs, actual risk, retention and budget. Record completion only after doing the work. If the lab is powered off, review collection health when it is next started instead of expecting continuous coverage.

## At each lab session / daily when active

- [ ] Confirm the Windows VM, forwarder, Azure Monitor Agent, DCR association and SIEMs are healthy; investigate missing data or unexpected collection gaps.
- [ ] Check latest Security events and time synchronization in Event Viewer, Splunk and Sentinel; match a known event by host, ID and timestamp.
- [ ] Review new alerts and incidents; label known tests, assess suspicious activity and document dispositions.
- [ ] Check Azure spend and ingestion for unexpected growth; investigate unusual volume before it becomes a cost problem.
- [ ] Keep a brief private activity log: date, checks, issues, action and next follow-up.

## Weekly when active

- [ ] Review detection results and false positives; test rule logic using authorized events and record changes.
- [ ] Review open vulnerability findings and remediation owners, target dates and exceptions.
- [ ] Check collection filters, forwarder/agent connectivity and audit settings after configuration changes.
- [ ] Review workspace/index access and storage/retention settings; verify no sensitive data has been accidentally shared.

## Monthly or after material change

- [ ] Check for approved Windows, Splunk, agent and platform updates; schedule a safe patch/rollback window.
- [ ] Review subscriptions, trial/licensing status, cost estimates, quotas and budgets; remember alerts are not spending caps.
- [ ] Reassess detection coverage and ATT&CK mapping against current lab objectives; investigate gaps and document limits.
- [ ] Validate backups or recovery procedures that actually exist; do not assume a snapshot is a tested backup.
- [ ] Review permissions, MFA, credentials and service identities; rotate or remove access according to your policy.
- [ ] Sanitize newly created evidence and update the repository only after verifying accuracy and redaction.

## Session close and restart

- [ ] Save permitted evidence privately; record open incidents, findings and next steps.
- [ ] Shut down or deallocate disposable compute if appropriate. Storage, retained data and other services may still incur charges.
- [ ] On restart, confirm the VM, agents, DCR, receiver and recent events before treating detections as operational.

## Completion record

For each task keep the **date, environment, actual result, evidence location, next action and owner** in a private log. Never put passwords, tokens, real accounts, unredacted events or sensitive asset details in Git. If an item was skipped or could not be verified, record it as such rather than marking it complete.
