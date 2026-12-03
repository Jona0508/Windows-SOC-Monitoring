# Windows Endpoint Security Monitoring and Threat Detection Using Splunk
![Windows SOC Monitoring Dashboard](Screenshots/dashboard-01.png)

## 1. Project Overview

This project demonstrates how Windows Security Event Logs can be collected, indexed, searched, and monitored using Splunk Enterprise.

The objective was to investigate Windows security activities, identify potentially suspicious events, and create a monitoring dashboard that presents important security information in an easily understandable format.

The investigation focused on authentication activity, account creation, security group modifications, process execution, and overall event distribution.

## 2. Project Objectives

- Import and analyze Windows Security Event Logs using Splunk Enterprise.
- Investigate successful and failed login events.
- Monitor user account creation and security group modifications.
- Analyze process creation activity.
- Identify activity that may require further security investigation.
- Build a Splunk dashboard to visualize security events and monitoring results.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Splunk Enterprise 10.6.2.5 | Log indexing, searching, and visualization |
| Windows 11 ARM | Windows endpoint environment |
| UTM | Virtual machine environment |
| Python 3.12 | EVTX log conversion |
| python-evtx | Reading Windows EVTX files |
| SPL | Searching and analyzing indexed events |

## 4. Lab Environment and Data Collection

Windows Security Event Logs were exported in EVTX format and transferred to the macOS host.

The EVTX file was converted into JSON Lines format using Python and the `python-evtx` library. The converted data was uploaded to Splunk Enterprise and stored in a dedicated index named `windows_security`.

The uploaded dataset contained **3,242 events**.

The Splunk search interface was used to investigate event records and build visualizations.

## 5. Security Event Investigations

The following Windows Security Event IDs were investigated:

| Event ID | Security Activity |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4720 | User account creation |
| 4732 | Security-enabled local group membership change |
| 4688 | Process creation |

### 5.1 Failed Logon Analysis — Event ID 4625

Four failed logon events were identified.

The observed target accounts were:
- SOC_LockTest: 3 attempts
- Jona: 1 attempt

The inspected events contained the status indicating an incorrect password. The observed logon type was interactive, and the IP address was the IPv6 loopback address.

**Finding:** Four failed login attempts were recorded. These events demonstrate how failed authentication activity can be identified and investigated. The available evidence does not establish an external attack or brute-force activity.

### 5.2 Successful Logon Analysis — Event ID 4624

A total of **579 successful logon events** were identified.

The extracted account distribution included:
- SYSTEM: 520
- Jona: 13
- LOCAL SERVICE: 8
- NETWORK SERVICE: 8
- DWM-1: 8
- UMFD-0: 8
- defaultuser0: 3
- Other Windows accounts and SOC_LockTest.

Most successful logons were associated with the SYSTEM account and Windows service-related accounts.

**Finding:** Successful authentication events were reviewed and grouped by account. This demonstrates how analysts can distinguish ordinary system activity from user logons that may require additional investigation.

### 5.3 User Account Creation — Event ID 4720

Five user account creation events were identified.

The records included:
- SOC_LockTest created by Jona.
- Jona created by a computer account.
- defaultuser0 created by a computer account.
- WDAGUtilityAccount created by a computer account.

**Finding:** Account creation activity was identified and reviewed. The SOC_LockTest records were consistent with lab testing, while the other records require system context before being classified as suspicious or benign.

### 5.4 Security Group Modification — Event ID 4732

Ten security group membership modification events were identified.

The observed target groups included:
- Users
- Administrators

Some events involved Jona, while others involved computer accounts.

**Finding:** Group modification events were identified, including changes involving the Administrators group. These events are important to monitor because changes to privileged groups can affect system access. The available member-name field did not identify every affected member, so privilege escalation cannot be concluded from these records alone.

### 5.5 Process Creation Analysis — Event ID 4688

A total of **371 process creation events** were identified.

Frequently observed processes included:
- svchost.exe
- smss.exe
- taskhostw.exe
- csrss.exe
- conhost.exe
- net.exe
- net1.exe
- runas.exe
- cmd.exe

The investigation reviewed process activity involving Windows utilities such as `net.exe`, `net1.exe`, `runas.exe`, and `cmd.exe`.

Some process command-line fields were empty, limiting the ability to determine the exact commands executed.

**Finding:** Process creation activity was analyzed and common Windows processes were identified. The presence of administrative utilities is not, by itself, evidence of malicious activity.

## 6. Splunk Monitoring Dashboard

A Splunk Classic Dashboard named **Windows SOC Monitoring Dashboard** was created.

The dashboard included six summary panels:
1. Failed Login Attempts
2. Successful Login Attempts
3. New User Account Creation
4. Security Group Membership Changes
5. Process Creation Activity
6. Total Windows Security Events

Additional visualizations included:
- Windows Security Event Trend
- Windows Security Event ID Distribution
- Failed Login Attempts by Account
- Successful Logins by Account
- Login Activity by Logon Type
- Account Creation Activity
- Security Group Modification Activity
- Process Creation by User
- Top Processes Executed
- Special Privilege Assignment Activity
- Credential Manager Activity
- Audit Policy Change Activity

The dashboard was designed to provide a centralized view of Windows security activity and support further investigation.

## 7. Key Results

| Investigation | Observed Events |
|---|---:|
| Total indexed events | 3,242 |
| Successful logons (4624) | 579 |
| Failed logons (4625) | 4 |
| Account creation (4720) | 5 |
| Group modifications (4732) | 10 |
| Process creation (4688) | 371 |

## 8. Limitations

- The project used exported Windows Security Event Logs rather than continuous enterprise log ingestion.
- The dataset contained records associated with more than one computer name.
- Some XML fields required extraction before they could be used in statistical searches.
- Some process command-line information was unavailable.
- Certain group modification events did not expose the affected member in the inspected field.
- The results represent a controlled lab investigation and do not establish that a real security incident occurred.

## 9. Skills Demonstrated

- Windows Security Event Log analysis
- Splunk Enterprise fundamentals
- Search Processing Language (SPL)
- Authentication monitoring
- Account management event investigation
- Security group change monitoring
- Process execution analysis
- Security dashboard creation
- Basic SOC investigation and evidence interpretation

## 10. Conclusion

This project provided practical experience in using Splunk Enterprise to investigate Windows Security Event Logs and visualize endpoint security activity.

By analyzing authentication events, account creation, group modifications, and process execution, the project demonstrated fundamental monitoring and investigation tasks relevant to a Tier 1 Security Operations Center analyst.

The completed dashboard provides a centralized view of the collected security events and serves as a foundation for further endpoint monitoring and threat detection exercises.
