# Cloud & Endpoint Threat Detection and Incident Response Using Splunk

## About the Project

I built this SOC lab to understand how security monitoring and threat detection work beyond theoretical cybersecurity concepts. My main objective was to gain practical experience in collecting security logs, writing detection queries, investigating suspicious activities and handling security alerts.

Instead of focusing on a single attack scenario, I designed the lab to monitor four different areas: Windows endpoint security, network activity, cloud IAM activity and website authentication.

Splunk Enterprise was used as the centralized SIEM platform, where security events from different sources were collected, searched, analyzed and visualized.

This is an independent, hands-on cybersecurity project developed in a controlled lab environment.

## Lab Environment

| Component | Configuration |
|---|---|
| Host Operating System | Windows 11 |
| Virtualization | VMware Workstation |
| Virtual Machines | Windows 10 and Linux |
| SIEM Platform | Splunk Enterprise |
| Endpoint Monitoring | Microsoft Sysmon |
| Log Collection | Splunk Universal Forwarder and configured log inputs |
| Splunk Index | soc_lab |
| Cloud Security Logs | Simulated AWS CloudTrail events |
| Web Application | Python Flask |
| Detection Language | Splunk Search Processing Language (SPL) |

## Project Architecture

The lab follows a centralized security monitoring architecture.

```text
Windows Security Logs ──────┐
                            │
Sysmon Endpoint Logs ───────┤
                            │
Network Activity ───────────┼──> Splunk Enterprise
                            │          |
Simulated AWS CloudTrail ───┤          v
                            │    SPL Detection Rules
Website Authentication ─────┘          |
                                       v
                                 Security Alerts
                                       |
                                       v
                               Alert Investigation
                                       |
                                       v
                              Incident Documentation
```

Different log sources generate security events that are collected and indexed in Splunk. Detection searches analyze these events for suspicious behavior, while scheduled alerts notify the analyst when predefined conditions are met.

The monitoring dashboard provides a centralized view of security activity and supports further investigation.

## Implementation Process

### 1. Setting Up the Lab

I prepared a virtual lab environment using VMware and configured Splunk Enterprise as the central monitoring platform.

The initial stage involved configuring log inputs, creating a dedicated Splunk index and checking whether security events were being received correctly.

### 2. Configuring Endpoint Monitoring

Windows Security Logs and Sysmon were used to monitor authentication activity, process execution, network connections and scheduled task creation.

Before developing detection rules, I verified the availability of relevant event IDs and their associated fields in Splunk.

### 3. Developing Detection Queries

I created individual SPL searches for six security scenarios.

The detection logic was based on event IDs, command-line arguments, network ports, authentication failures and IAM policy attachment activity.

For authentication-related detections, time windows and event thresholds were used to distinguish repeated suspicious activity from isolated events.

### 4. Testing and Configuring Alerts

Controlled security activities were generated within the lab to evaluate the detection searches.

After reviewing matching events, the searches were configured as scheduled Splunk alerts with appropriate triggering conditions.

### 5. Security Investigation

The investigation process involved examining available event fields, identifying affected systems and reviewing the surrounding activity.

The objective was not simply to generate alerts, but to understand why an alert appeared and what additional evidence would be required before classifying it as a security incident.

### 6. Dashboard Development

I created an Enterprise SOC Monitoring Dashboard to consolidate all six detection scenarios into a single monitoring interface.

The dashboard includes security event counts, event trends, authentication activity, suspicious network connections and cloud IAM investigation details.

## Security Detection Scenarios

### SOC-001 — Repeated Windows Failed Logins

**Log source:** Windows Security Event Logs  
**Event ID:** 4625

This detection identifies repeated authentication failures on a Windows system.

The configured detection condition is three or more failed login attempts on a host within five minutes.

During investigation, relevant fields include the affected host, account name, timestamp, logon type and source address when available.

Repeated authentication failures may indicate password guessing, brute-force activity or incorrect credentials used by a legitimate user.

**Dashboard result:** 8 failed authentication events.

### SOC-002 — Encoded PowerShell Execution

**Log source:** Microsoft Sysmon  
**Event ID:** 1

PowerShell is commonly used for legitimate system administration. However, encoded commands can also be used to conceal suspicious execution.

This detection monitors process creation events for potentially suspicious Base64-encoded PowerShell commands.

Investigation requires reviewing the command line, parent process, executing account and the purpose of the command.

Encoded execution alone does not establish malicious intent.

**Dashboard result:** 2 encoded PowerShell execution events.

### SOC-003 — External NetBIOS Traffic

**Log source:** Microsoft Sysmon  
**Event ID:** 3  
**Protocol:** UDP  
**Destination port:** 137

This detection monitors outbound NetBIOS Name Service traffic directed toward potentially external IPv4 addresses.

During the investigation, I reviewed the source IP address, destination IP addresses, network protocol, destination port and associated process.

The dashboard recorded a significantly higher volume of events for this detection compared with the other scenarios.

This highlighted the importance of investigating network behavior and tuning detection rules rather than treating every matching event as a confirmed threat.

**Dashboard result:** 787 matching network events.

**Observed alert severity:** Medium.

### SOC-004 — Scheduled Task Persistence

**Log source:** Windows Security Event Logs  
**Event ID:** 4698

Scheduled tasks are commonly used for legitimate automation. They can also be misused to maintain persistence on a compromised system.

This detection identifies newly created scheduled tasks for further investigation.

An analyst should review the task name, creator account, executable path, scheduled action and whether the activity was authorized.

**Dashboard result:** 4 scheduled task creation events.

**Observed alert severity:** Medium.

### SOC-005 — AWS IAM Privilege Escalation

**Log source:** Simulated AWS CloudTrail events

This detection focuses on potentially unauthorized attachment of the AdministratorAccess policy to IAM users.

Administrative policy attachments are security-sensitive because they can significantly increase an identity's permissions.

The investigation dashboard displayed the initiating identity, target IAM user, source IP address, timestamp and AWS region.

The simulated investigation records included Developer01 and Developer02 in the us-east-1 region.

This scenario helped me understand how cloud identity and access management events can be analyzed within a centralized SIEM platform.

**Dashboard result:** 2 matching IAM events.

**Observed alert severity:** High.

**Note:** This scenario uses simulated CloudTrail logs rather than evidence of a compromised production AWS environment.

### SOC-006 — Website Brute-Force Detection

**Log source:** Flask website authentication logs

I used website authentication events to develop a detection for repeated failed login attempts.

The configured rule identifies five or more authentication failures associated with the same source IP address and username within five minutes.

The investigation dashboard compares failed and successful authentication events and identifies sources responsible for repeated login failures.

The observed source address was 127.0.0.1, consistent with local lab testing.

**Dashboard result:** 15 failed website login attempts.

**Observed alert severity:** Medium.

## Security Monitoring Results

The following results were recorded in the Enterprise SOC Monitoring Dashboard with a seven-day time range selected.

| Detection Scenario | Matching Events |
|---|---:|
| Windows Failed Authentication | 8 |
| Encoded PowerShell Execution | 2 |
| External NetBIOS Traffic | 787 |
| Scheduled Task Creation | 4 |
| AWS IAM Policy Attachment | 2 |
| Website Failed Authentication | 15 |
| **Total** | **818** |

The recorded values represent matching security events, not 818 confirmed attacks or independent security incidents.

All six detection rules were configured and enabled in Splunk.

Retained triggered-alert screenshots demonstrate successful alert generation for SOC-003, SOC-004, SOC-005 and SOC-006. Dashboard results are also available for SOC-001 and SOC-002.

## SOC Analyst Investigation Workflow

The investigation approach used throughout the project follows a basic SOC analyst workflow:

1. Review the security alert and understand its triggering condition.
2. Identify the affected host, user or application.
3. Examine the original security events.
4. Review relevant timestamps, processes and network information.
5. Determine whether the activity is expected or suspicious.
6. Collect supporting evidence.
7. Assess the potential security impact.
8. Document findings and recommend appropriate response actions.

In a production environment, containment or remediation would require additional validation, authorization and escalation according to organizational procedures.

## Challenges Faced During Implementation

### Log Ingestion

One of the initial challenges was ensuring that Splunk received the required endpoint events. Troubleshooting involved reviewing log inputs, forwarder configuration and index availability.

### Detection Query Accuracy

Some searches initially failed to return the expected results. I reviewed available log fields and adjusted the detection logic based on the actual event structure.

This helped me understand that detection queries must be adapted to the available telemetry rather than copied without verification.

### Timestamp Differences

Differences between event timestamps and search time ranges affected the visibility of security events.

Resolving these issues improved my understanding of time-based investigations and scheduled detection searches.

### Alert Validation

Creating a detection search did not automatically guarantee that the corresponding alert would trigger correctly.

I had to review scheduling, search windows and triggering conditions to validate the alert behavior.

### High-Volume Network Events

The NetBIOS detection generated considerably more matching events than other detections.

This demonstrated the need for alert tuning, contextual analysis and false-positive management in security operations.

## Technical Skills Developed

Through this project, I gained practical exposure to:

- Splunk Enterprise and SIEM operations
- SPL-based detection development
- Windows Security Event Log analysis
- Sysmon endpoint monitoring
- Security alert configuration and validation
- Authentication attack investigation
- Network traffic analysis
- Cloud IAM security monitoring
- Security dashboard development
- Alert triage and incident documentation
- Detection troubleshooting
- False-positive identification

## Project Documentation and Evidence

The project evidence consists of security dashboard screenshots, configured detection rules, triggered alerts, network investigation results and simulated cloud IAM investigation records.

The detailed project report explains the lab implementation, detection methodology, investigation procedures, results and technical limitations.

Some original SPL searches and individual triggered-alert screenshots are no longer available. Reconstructed detection queries in the technical documentation are identified as examples rather than original exported configurations.

## Future Improvements

I plan to extend this project by introducing:

- Additional Linux security detections.
- Threat intelligence enrichment.
- More advanced SPL correlation searches.
- Automated alert enrichment.
- Detection rule tuning and suppression.
- Additional MITRE ATT&CK coverage.
- Improved incident response playbooks.

## Conclusion

Building this project helped me understand the relationship between log collection, detection engineering, security monitoring and incident investigation.

The most valuable part of the project was troubleshooting the environment and understanding why certain detections worked, why others required adjustments and why security alerts need further investigation before being classified as incidents.

This project represents my practical foundation in security operations and my ongoing preparation for an entry-level SOC Analyst role.

## Author

**Kamma Sathish**

B.Tech — Computer Science and Engineering, 2026

Interested in Security Operations, Threat Detection and Blue Team Cybersecurity.

GitHub: https://github.com/sathishkamma
