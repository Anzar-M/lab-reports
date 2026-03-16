Index

Incident Metadata 

Executive Summary

Technical Analysis
- Affected Systems & Data
- Evidence Sources & Analysis
- Indicators of Compromise (IoCs)
- Root Cause Analysis
- Technical Timeline
- Nature of the Attack

Impact Analysis

Response and Recovery Analysis
- Immediate Response Actions
- Eradication Measures
- Recovery Steps
- Post-Incident Actions
Annex A – Technical Timeline


# Incident Metadata

**Incident ID:** INC-2026-001  
**Incident Severity:** High  
**Incident Status:** Resolved  

## Incident Overview

Unauthorized Remote Desktop Protocol (RDP) access was identified on a Windows 10 workstation following a series of repeated authentication attempts originating from an external host (192.168.1.12). The activity included multiple failed login attempts consistent with credential brute-force behavior, followed by a successful authentication using valid credentials.

After gaining access, the attacker executed administrative commands, created additional local administrator accounts, and established persistence through a scheduled task configured to execute on user logon.

Security monitoring systems detected abnormal authentication patterns, triggering an investigation. The incident response process involved triaging authentication events, correlating Windows Security Event logs, identifying the source of the attack, and executing containment and eradication actions on the affected system.

The compromise was limited to a single endpoint. No evidence of lateral movement or additional system compromise was identified during investigation.


# Executive Summary

A Windows 10 endpoint within the monitored environment was targeted with a credential brute-force attack over Remote Desktop Protocol (RDP). The malicious activity originated from host 192.168.1.12 and used credential lists to attempt authentication.

Multiple failed authentication attempts were recorded before successful access was achieved using valid credentials. After access was obtained, the attacker created additional administrator accounts and established persistence through a scheduled task.

The activity was detected through SIEM telemetry and investigated using Wazuh dashboards and query capabilities. Containment actions were executed directly on the compromised host to revoke access, remove persistence, and block the attacker’s IP address.

The incident was fully contained with no evidence of lateral movement to other endpoints.


# Technical Analysis

The attack activity generated several indicators across Windows Security Event logs and Wazuh alert telemetry.

Key behaviors observed included:

- Repeated failed RDP authentication attempts  
- Successful logon events following brute-force activity  
- Privileged account logons  
- Creation of additional local administrator accounts  
- Scheduled task persistence mechanism  

File integrity monitoring was also configured within the monitored environment and used to validate alert escalation and detection tuning.

Security telemetry was analyzed through Wazuh dashboards, threat hunting queries, and direct log inspection.


# Affected Systems & Data

## Primary Affected Asset

- Windows 10 Virtual Machine (Wazuh Agent)

## Monitored Systems in Environment

- Wazuh SIEM (Docker deployment)  
- Ubuntu 22.04 container agent  
- Windows 10 virtual machine agent  

No evidence was identified indicating that sensitive organizational data was accessed or compromised.

# Evidence Sources & Analysis

## SIEM Telemetry

- Wazuh authentication alerts  

- Security event correlation  

- Threat hunting dashboard

## Windows Event Logs

- Event ID 4625 – Failed Logon  
- Event ID 4624 – Successful Logon  
- Event ID 4672 – Special Privileges Assigned  

## Endpoint Investigation

- Local account enumeration  
- Scheduled task review  
- Persistence checks  
>These sources allowed correlation between authentication attempts, successful compromise, and post-compromise actions.


# Indicators of Compromise (IoCs)

**Attacker Source IP**  
192.168.1.12  

**Compromised Account**  
WORKGROUP\win  

**Unauthorized Accounts Created**

- backupadmin  
- eviladmin  

**Persistence Mechanism**

- Scheduled task named "systemupdate" configured to run on logon


# Root Cause Analysis

The root cause of the compromise was weak authentication security combined with exposed Remote Desktop access.

The RDP service on the Windows system allowed repeated authentication attempts without additional controls such as multi-factor authentication or network access restrictions. This allowed a brute-force attack to eventually succeed once valid credentials were attempted.

After authentication, the attacker leveraged legitimate Windows administrative utilities to create accounts and establish persistence.


# Technical Timeline

## Initial Compromise

Credential brute-force activity began against the Windows endpoint via RDP using credential lists.

Multiple authentication failures were logged before valid credentials were successfully used.

## Privileged Access

After login, the attacker executed commands via PowerShell and created additional administrative accounts.

## Persistence Creation

A scheduled task named "systemupdate" was created to maintain access upon user logon.

## Detection

Authentication anomalies were observed within the Wazuh dashboard and through event queries.

## Containment

Administrative actions were taken to reset credentials, remove RDP access, and block the attacker source IP.

## Eradication

Backdoor accounts and persistence mechanisms were removed.

## Recovery

System integrity checks were performed and no further malicious activity was identified.


# Nature of the Attack

The incident involved a credential brute-force attack targeting exposed Remote Desktop services.

After authentication succeeded, the attacker executed common post-exploitation actions typically seen in similar incidents:

- Creation of additional administrator accounts  
- Privilege escalation  
- Persistence via scheduled tasks  

> The attack relied entirely on legitimate system utilities rather than malware.


# Impact Analysis

At the time of analysis, no evidence was identified indicating that organizational data was accessed, modified, or exfiltrated during the incident. However, the activity demonstrates several potential impacts that could arise from similar unauthorized access in a production environment.

**Customers**  
Potential exposure of customer data if systems containing sensitive information were accessed or compromised.

**Employees**  

Risk of employee account compromise, including unauthorized access to internal systems and resources.

**Business Partners**  
Indirect access risk if interconnected systems or shared resources were leveraged to move laterally into partner environments.

**Internal Security and IT Teams**  
Increased operational workload due to incident investigation, containment activities, and system monitoring.

**Regulatory and Compliance Authorities**  
Potential regulatory notification or reporting requirements depending on the nature and scope of any confirmed data exposure.

**Shareholders and Organizational Leadership**  
Potential reputational damage and financial impact resulting from security incidents and associated response costs.


# Response and Recovery Analysis

The response process followed by SOC for incident handling in stages:

1. Detection  
2. Investigation  
3. Containment  
4. Eradication  
5. Recovery  

SIEM telemetry enabled rapid identification of authentication anomalies and allowed investigators to scope the attack.

Host-level remediation actions successfully removed attacker access and persistence.


# Immediate Response Actions

- Identification of abnormal authentication activity  
- Investigation of failed and successful logon events  
- Confirmation of attacker source IP  

## Revocation of Access

- Password reset for compromised account  
- Removal from Remote Desktop Users group  

## Containment Strategy

- Blocking attacker IP via Windows firewall  
- Terminating active sessions  


# Eradication Measures

## Persistence Removal

- Scheduled task "systemupdate" deleted

## Account Remediation

- Removal of unauthorized administrator accounts

## Privilege Review

- Audit of administrator group membership


# Recovery Steps

## System Validation

- Windows Defender quick scan  
- Startup program audit  
- Review of login events  

## Operational Verification

- Confirmation that no additional persistence mechanisms existed  
- Verification that authentication behavior returned to baseline  


# Post-Incident Actions

## Monitoring

- Continued authentication monitoring within SIEM

## Lessons Learned

- Strong authentication controls are essential for exposed services  
- SIEM correlation significantly improves detection visibility  
- Persistence checks are necessary before incident closure  


# Annex A

## Technical Timeline (Condensed)

1. RDP brute-force attack initiated  
2. Multiple failed authentication attempts recorded  
3. Successful login achieved  
4. Administrative accounts created  
5. Scheduled task persistence established  
6. Activity detected in Wazuh SIEM  
7. Incident investigation performed  
8. Credentials reset and RDP access revoked  
9. Attacker IP blocked  
10. Persistence and backdoor accounts removed  
11. System validated and incident closed
