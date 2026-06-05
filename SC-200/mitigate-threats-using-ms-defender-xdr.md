# Mitigate Threats Using Microsoft Defender XDR

Microsoft Defender XDR is an integrated threat protection suite with solutions that detect malicious activity across email, endpoints, apps, and identity.
These solutions provide a complete attack chain compromise story that enables a complete understanding of the threat.

As a SOC Analyst working at a company that implements Microsoft Defender XDR solutions, you must understand how Extended Detection and Response (XDR) combines signals from:

- Endpoints
- Identity
- Email
- Applications

..to detect and mitigate threats.

# Explore XDR Response Use Cases

**Detection of Threat**
Victim receives a malicious email on a personal email account not protected by Microsoft Defender for Office 365 (MDO) or a USB drive and opens the attachment. Once the email opens, malware infects the computer.  
The user is unaware that an attack occurred, but MDE detects the attack, raises an alert to security operations, and provides details about the threat to the security team.  
Disable user access from device while infected - MDE communicates to Intune that the risk level has changed.  
An Intune Compliance Policy configured with an MDE risk level severity is triggered and marks the account as non-compliant with organizational policy.  
The Conditional Access created in Microsoft Entra ID blocks user access to apps.

**Remediation**
MDE remediates threats - either via automated remediation, security analyst approval of automated remediation, or analyst manual investigation of threat.  
MDE also remediates this threat across the enterprise and across the broader MDE customer base by contributing information about this attack to the Microsoft Threat Intelligence system.

**Share Intelligence and Restore Access**
Restore access - once the infected devices are remediated, MDE signals Intune to change the device risk status and Microsoft Entra ID Conditional Access, then allows access to enterprise resources.  
Remediate threat variants in MDO and others - the threat signals in Microsoft Threat Intelligence are used by Microsoft tools, securing other parts of your organization's attack surface.  
MDO and Microsoft Defender for Cloud use the signals to detect and remediate threats in email, office collaboration, Azure, etc..

**Access Restricted**
Conditional Access knows about device risk because MDE notified Intune, which then updated the compliance status of the device in Microsoft Entra ID.

During this time, the user is restricted from accessing corporate resources. This applies to all new resource requests and blocks any current access to resources that support continuous access evaluation (CAE).  
People are able to do general internet productivity tasks, like research YouTube, Wiki, etc., that doesn't require corporate authentication, but won't have access to corporate resources.

**Access Restored**
Once the threat is remediated and cleaned up, MDE triggers Intune to update Microsoft Entra ID and Conditional Access restored the user's access to corporate resources.

This mitigates risks to the organization by ensuring attackers who might be in control of the devices can't access corporate resources, while minimizing impact on user productivity to minimize disruption of business processes.

# Understand Microsoft Defender XDR in a SOC

**Security Operations Model - Functions and Tools**
Each function/team has a primary focus area and also must collaborate closely with other functions and outside teams to be effective.

**Triage and Automation**
Start with handling reactive alerts - which begins with:

- **Automation** - Near real-time resolution of known incident types with automation. These are well-defined attacks that the organization has seen many times.

- **Triage (AKA Tier I)** - Triage analysts focus on rapid remediation of a high volume of well-known incident types that still require (quick) human judgement. These are often tasked with approving automated remediation workflows and identifying anything anomalous or interesting that warrant escalation or consultation with investigation (Tier II) teams.

Key lessons for Triage and Automation:
- **90% true positive** - Recommend setting a quality standard of 90% true positive for any alert feeds that require an analyst to respond so analysts aren't required to respond to a high volume of false alarms.
- **Alert ratio** - In Microsoft's experience from Cyber Defense Operations Center, XDR alerts produce most of the high-quality alerts, with remainders coming from user reported issues, classic log query based alerts, and other sources.
- **Automation** is a key enabler for triage teams as it helps empower these analysts and reduce the burden of manual effort (e.g., provide automated investigation and then prompt them for a human review before approving the remediation sequence that was automatically built for the incident).
- **Tool Integration** - One of the most powerful time saving technologies that improved time to remediation in Microsoft's CDOC is the integration of XDR tools together into Microsoft XDR so analysts have a single console for endpoint, email, identity, etc.. This integration enables analysts to rapidly discover and clean up attacker phishing emails, malware, and compromised accounts before they can do significant damage.
- **Focus** - Teams can't maintain high speed of resolution for all types of technologies and scenarios, so they keep their focus narrow on a few technical areas and/or scenarios. Most often this is on user productivity, like email, endpoint AV alerts (versus EDR that goes into investigations), and first response for user reports.

**Investigation and Incident Management (Tier II)**
This team serves as the escalation point for issues from Triage (Tier I) and directly monitors alerts that indicate a more sophisticated attacker.  
Specifically, alerts that trigger behavioral alerts, special case alerts related to business-critical assets, and monitoring for ongoing attack campaigns.  
Proactively, this team also periodically reviews the Triage team alert queue and can proactively hunt using XDR tools in their spare time.

Provides deeper investigation into a lower volume of more complex attacks, often multi-stage attacks conducted by human attack operators.  
This team pilots new/unfamiliar alert types to document processes for Triage team and automation, often including alerts generated by Microsoft Defender for Cloud on cloud hosted apps, VMs, containers, and Kubernetes, SQL databases, etc.

**Incident Management** - This team takes on the non-technical aspects of managing incidents including coordination with other teams like communications, legal, leadership, and other business stakeholders.

**Hunt and Incident Management (Tier III)**
This is a multi-disciplinary team focused on identifying attackers that could have slipped through the reactive detections and handling major business-impacting events.

**Hunt** - This team proactively hunts for undetected threats, assists with escalations and advanced forensics for reactive investigations, and refines alerts/automation. These teams operate in a more hypothesis-driven model than a reactive alert model, and are also where red/purple teams connect with security operations.

**How It Comes Together**

1. Triage (Tier I): Analyst claims a malware alert from the queue and investigates (e.g., with MD XDR console)
2. While most Triage cases are rapidly remediated and closed, this time the analyst observes that malware might require more involved/advanced remediation (e.g., device isolation and cleanup). Triage escalates the case to Investigation analyst (Tier II), who takes lead for investigation. The Triage team has the option to stay involved and learn more (Investigation team might use Sentinel or another SIEM for broader context).
3. Investigation verifies investigation conclusions (or digs further into it) and proceeds with remediation, then closes the case.
4. Later, Hunt (Tier III), might notice this case while reviewing closed incidents to scan for commonalities or anomalies worth digging into:
	- Detections that might be eligible for auto-remediation
	- Multiple similar incidents that might have a common root cause
	- Other potential process/tool/alert improvements.

**Threat Intelligence**
Threat intelligence teams provide context and insights to support all other functions (using a threat intel platform (TIP) in larger organizations).  
This could include many different facets, including:
- Reactive technical research for active incidents
- Proactive technical research into attacker groups, attack trends, high profile attacks, emerging techniques, etc..
- Strategic analysis, research, and insights to inform business and technical processes and priorities
- Etc.

# Microsoft Security Graph

Provides a unified programmable model that you can use to access the data in MS365, Windows, and Enterprise Mobility + Security.  
You can use the data in Microsoft Graph to build customized apps for your organization.

Microsoft Graph API offers a single endpoint. You can use REST APIs or SDKs to access the endpoint and build apps that support M365 scenarios.  
Microsoft Graph also includes a powerful set of services that manage user and device identity, access, compliance and security and help protect organizations from data leakage or loss.

**What's In Microsoft Graph?**
Microsoft Graph exposes REST APIs and client libraries to access data on the following Microsoft cloud services:

- MS365 core services: Bookings, calendar, excel, etc..
- Enterprise Mobility + Security services
- Windows services
- Dynamics 365 Business Central services

**Microsoft Graph Security API**
The Microsoft Graph security API is an intermediary service/broker that provides a single, programmatic interface to connect multiple Microsoft Graph security providers.  
Requests to Microsoft Graph security API are federated to all applicable security providers. The results are aggregated and returned to the requesting application in a common schema.

Developers can use the Security Graph to build intelligent security services that:

- Integrate and correlate security alerts from multiple sources
- Stream alerts to SIEM solutions
- Automatically send threat indicators to Microsoft security solutions to enable alert, block, or allow actions
- Unlock contextual data to inform investigations
- Discover opportunities to learn from the data and train your security solutions
- Automate SecOps for greater efficiency

**Use the Microsoft Graph Security API**
Two versions of Microsoft Graph Security API:

- Microsoft Graph REST API v1.0
- Microsoft Graph REST API Beta

Beta version provides new or enhanced APIs that are still in preview status.  
APIs in preview status are subject to change, and may break existing scenarios without notice.

For SOC Analysts, both Microsoft Graph API versions support advanced hunting using the `runHuntingQuery` method.  
This method includes a query in KQL.

Advanced hunting example in XDR:

```
POST https://graph.microsoft.com/v1.0/security/runHuntingQuery

{
    "Query": "DeviceProcessEvents | where InitiatingProcessFileName =~ \"powershell.exe\" | project Timestamp, FileName, InitiatingProcessFileName | order by Timestamp desc | limit 2"
}
```

