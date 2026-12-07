# Interview preparation

## A truthful project story

> I described a home SOC lab where I worked with Splunk and Microsoft Sentinel in Azure to review Windows security events. My project description reports more than 50,000 events; I no longer have the original logs or measurement period, so I treat that as a self-reported figure rather than independently verified evidence. I also described mapping detection activity to MITRE ATT&CK, prioritizing Nessus and OpenVAS findings by risk, and documenting incidents. I've created a proposed rebuild guide and maintenance checklist to recreate and validate those capabilities, rather than presenting the lost documents as recovered evidence.

Use this as a starting point; adjust the words to your own recollection. Don't say a query, threshold, architecture choice, incident result, or maintenance task in this repository was part of the original lab unless you can personally confirm it. Do not say the rebuilt lab is running until it actually is.

## Questions to practice

**Why use both Splunk and Sentinel?**  
They offer different ways to collect, search and investigate security data. In the proposed design, each receives Windows events and can be used to practice its own search and alert workflow. The same event may be present in both, so adding counts would inflate unique volume.

**What does a failed logon tell you?**  
A 4625 shows that an attempted logon failed on the system that recorded it. I'd check the account, logon type, timing and source, then compare related events and expected activity. One failure is common and is not proof of an attack.

**How would you use MITRE ATT&CK?**  
I would map a detection to the behavior it could reveal, explain the evidence and limits, and test whether the rule surfaces the expected data. Repeated suspicious failures may fit T1110, but the mapping does not establish attacker intent.

**How would you prioritize a scanner finding?**  
I would validate the asset and finding, then consider severity together with exploit likelihood, exposure, impact and compensating controls. I'd record a fix owner and due date, track remediation and verify the result. The old Nessus and OpenVAS reports are not available, so I would not invent a specific finding.

**How would you investigate an alert?**  
I would validate the signal and whether it is a lab test, establish the timeline and affected account or host, gather context, determine a reasonable disposition, and record the evidence, response and remaining uncertainty.

**How do you maintain confidence in the lab?**  
For a rebuilt environment, I'd routinely check source auditing, agent/forwarder health, recent ingestion, detections, access, patching and costs. These are proposed practices until I perform and document them.

## Before an interview

- [ ] Review the difference between self-reported history and the proposed rebuild.
- [ ] Be ready to explain what 50,000+ counts—and admit that the original period and deduplication method are unknown.
- [ ] Pick an example only if you actually remember it or have new evidence. Avoid inventing an incident or resolution.
- [ ] Practice a short explanation of one detection, a false-positive possibility, risk prioritization and a verification step.
- [ ] After rebuilding, replace hypothetical language with verifiable specifics and dated, sanitized evidence.
