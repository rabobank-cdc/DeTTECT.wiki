**Content:**
- [Enterprise](#enterprise)
- [Mobile](#mobile)
- [ICS](#ics)


## Enterprise
The below mapping from data sources/data components to platforms is created on the information provided by MITRE within the [data source objects](https://attack.mitre.org/datasources/). Also, note that the below is only listing data components that are actually referenced by a technique. Therefore it does not include all data components as referenced in the STIX repository.

| Data source | PRE | Windows | macOS | Linux | Office 365 | Azure AD | Google Workspace | SaaS | IaaS | Network | Containers | 
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| [DHCP](DeTT&CT-data-sources#DHCP) *[DeTT&CT data source]* |    | X | X | X |   |   |   |   |   |   |   |
| [Email](DeTT&CT-data-sources#Email) *[DeTT&CT data source]* |    | X | X | X | X |   | X | X |   |   |   |
| [Internal DNS](DeTT&CT-data-sources#Internal-DNS) *[DeTT&CT data source]* |    | X | X | X |   |   |   |   | X | X | X |
| [Web](DeTT&CT-data-sources#Web) *[DeTT&CT data source]* |    | X | X | X | X |   | X | X | X | X | X |
| Active Directory: [Active Directory Credential Request](https://attack.mitre.org/datasources/DS0026/#Active%20Directory%20Credential%20Request) |    |   |   |   |   |   |   |   |   |   |   |
| Active Directory: [Active Directory Object Access](https://attack.mitre.org/datasources/DS0026/#Active%20Directory%20Object%20Access) |    |   |   |   |   |   |   |   |   |   |   |
| Active Directory: [Active Directory Object Creation](https://attack.mitre.org/datasources/DS0026/#Active%20Directory%20Object%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Active Directory: [Active Directory Object Deletion](https://attack.mitre.org/datasources/DS0026/#Active%20Directory%20Object%20Deletion) |    |   |   |   |   |   |   |   |   |   |   |
| Active Directory: [Active Directory Object Modification](https://attack.mitre.org/datasources/DS0026/#Active%20Directory%20Object%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| Application Log: [Application Log Content](https://attack.mitre.org/datasources/DS0015/#Application%20Log%20Content) |    |   |   |   |   |   |   |   |   |   |   |
| Certificate: [Certificate Registration](https://attack.mitre.org/datasources/DS0037/#Certificate%20Registration) |    |   |   |   |   |   |   |   |   |   |   |
| Cloud Service: [Cloud Service Disable](https://attack.mitre.org/datasources/DS0025/#Cloud%20Service%20Disable) |    |   |   |   |   |   |   |   |   |   |   |
| Cloud Service: [Cloud Service Enumeration](https://attack.mitre.org/datasources/DS0025/#Cloud%20Service%20Enumeration) |    |   |   |   |   |   |   |   |   |   |   |
| Cloud Service: [Cloud Service Metadata](https://attack.mitre.org/datasources/DS0025/#Cloud%20Service%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| Cloud Service: [Cloud Service Modification](https://attack.mitre.org/datasources/DS0025/#Cloud%20Service%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| Cloud Storage: [Cloud Storage Access](https://attack.mitre.org/datasources/DS0010/#Cloud%20Storage%20Access) |    |   |   |   |   |   |   |   |   |   |   |
| Cloud Storage: [Cloud Storage Creation](https://attack.mitre.org/datasources/DS0010/#Cloud%20Storage%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Cloud Storage: [Cloud Storage Deletion](https://attack.mitre.org/datasources/DS0010/#Cloud%20Storage%20Deletion) |    |   |   |   |   |   |   |   |   |   |   |
| Cloud Storage: [Cloud Storage Enumeration](https://attack.mitre.org/datasources/DS0010/#Cloud%20Storage%20Enumeration) |    |   |   |   |   |   |   |   |   |   |   |
| Cloud Storage: [Cloud Storage Metadata](https://attack.mitre.org/datasources/DS0010/#Cloud%20Storage%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| Cloud Storage: [Cloud Storage Modification](https://attack.mitre.org/datasources/DS0010/#Cloud%20Storage%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| Command: [Command Execution](https://attack.mitre.org/datasources/DS0017/#Command%20Execution) |    |   |   |   |   |   |   |   |   |   |   |
| Container: [Container Creation](https://attack.mitre.org/datasources/DS0032/#Container%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Container: [Container Enumeration](https://attack.mitre.org/datasources/DS0032/#Container%20Enumeration) |    |   |   |   |   |   |   |   |   |   |   |
| Container: [Container Start](https://attack.mitre.org/datasources/DS0032/#Container%20Start) |    |   |   |   |   |   |   |   |   |   |   |
| Domain Name: [Active DNS](https://attack.mitre.org/datasources/DS0038/#Active%20DNS) |    |   |   |   |   |   |   |   |   |   |   |
| Domain Name: [Domain Registration](https://attack.mitre.org/datasources/DS0038/#Domain%20Registration) |    |   |   |   |   |   |   |   |   |   |   |
| Domain Name: [Passive DNS](https://attack.mitre.org/datasources/DS0038/#Passive%20DNS) |    |   |   |   |   |   |   |   |   |   |   |
| Drive: [Drive Access](https://attack.mitre.org/datasources/DS0016/#Drive%20Access) |    |   |   |   |   |   |   |   |   |   |   |
| Drive: [Drive Creation](https://attack.mitre.org/datasources/DS0016/#Drive%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Drive: [Drive Modification](https://attack.mitre.org/datasources/DS0016/#Drive%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| Driver: [Driver Load](https://attack.mitre.org/datasources/DS0027/#Driver%20Load) |    |   |   |   |   |   |   |   |   |   |   |
| Driver: [Driver Metadata](https://attack.mitre.org/datasources/DS0027/#Driver%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| File: [File Access](https://attack.mitre.org/datasources/DS0022/#File%20Access) |    |   |   |   |   |   |   |   |   |   |   |
| File: [File Creation](https://attack.mitre.org/datasources/DS0022/#File%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| File: [File Deletion](https://attack.mitre.org/datasources/DS0022/#File%20Deletion) |    |   |   |   |   |   |   |   |   |   |   |
| File: [File Metadata](https://attack.mitre.org/datasources/DS0022/#File%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| File: [File Modification](https://attack.mitre.org/datasources/DS0022/#File%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| Firewall: [Firewall Disable](https://attack.mitre.org/datasources/DS0018/#Firewall%20Disable) |    |   |   |   |   |   |   |   |   |   |   |
| Firewall: [Firewall Enumeration](https://attack.mitre.org/datasources/DS0018/#Firewall%20Enumeration) |    |   |   |   |   |   |   |   |   |   |   |
| Firewall: [Firewall Metadata](https://attack.mitre.org/datasources/DS0018/#Firewall%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| Firewall: [Firewall Rule Modification](https://attack.mitre.org/datasources/DS0018/#Firewall%20Rule%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| Firmware: [Firmware Modification](https://attack.mitre.org/datasources/DS0001/#Firmware%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| Group: [Group Enumeration](https://attack.mitre.org/datasources/DS0036/#Group%20Enumeration) |    |   |   |   |   |   |   |   |   |   |   |
| Group: [Group Metadata](https://attack.mitre.org/datasources/DS0036/#Group%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| Group: [Group Modification](https://attack.mitre.org/datasources/DS0036/#Group%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| Image: [Image Creation](https://attack.mitre.org/datasources/DS0007/#Image%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Image: [Image Deletion](https://attack.mitre.org/datasources/DS0007/#Image%20Deletion) |    |   |   |   |   |   |   |   |   |   |   |
| Image: [Image Metadata](https://attack.mitre.org/datasources/DS0007/#Image%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| Image: [Image Modification](https://attack.mitre.org/datasources/DS0007/#Image%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| Instance: [Instance Creation](https://attack.mitre.org/datasources/DS0030/#Instance%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Instance: [Instance Deletion](https://attack.mitre.org/datasources/DS0030/#Instance%20Deletion) |    |   |   |   |   |   |   |   |   |   |   |
| Instance: [Instance Enumeration](https://attack.mitre.org/datasources/DS0030/#Instance%20Enumeration) |    |   |   |   |   |   |   |   |   |   |   |
| Instance: [Instance Metadata](https://attack.mitre.org/datasources/DS0030/#Instance%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| Instance: [Instance Modification](https://attack.mitre.org/datasources/DS0030/#Instance%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| Instance: [Instance Start](https://attack.mitre.org/datasources/DS0030/#Instance%20Start) |    |   |   |   |   |   |   |   |   |   |   |
| Instance: [Instance Stop](https://attack.mitre.org/datasources/DS0030/#Instance%20Stop) |    |   |   |   |   |   |   |   |   |   |   |
| Internet Scan: [Response Content](https://attack.mitre.org/datasources/DS0035/#Response%20Content) |    |   |   |   |   |   |   |   |   |   |   |
| Internet Scan: [Response Metadata](https://attack.mitre.org/datasources/DS0035/#Response%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| Kernel: [Kernel Module Load](https://attack.mitre.org/datasources/DS0008/#Kernel%20Module%20Load) |    |   |   |   |   |   |   |   |   |   |   |
| Logon Session: [Logon Session Creation](https://attack.mitre.org/datasources/DS0028/#Logon%20Session%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Logon Session: [Logon Session Metadata](https://attack.mitre.org/datasources/DS0028/#Logon%20Session%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| Malware Repository: [Malware Content](https://attack.mitre.org/datasources/DS0004/#Malware%20Content) |    |   |   |   |   |   |   |   |   |   |   |
| Malware Repository: [Malware Metadata](https://attack.mitre.org/datasources/DS0004/#Malware%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| Module: [Module Load](https://attack.mitre.org/datasources/DS0011/#Module%20Load) |    |   |   |   |   |   |   |   |   |   |   |
| Named Pipe: [Named Pipe Metadata](https://attack.mitre.org/datasources/DS0023/#Named%20Pipe%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| Network Share: [Network Share Access](https://attack.mitre.org/datasources/DS0033/#Network%20Share%20Access) |    |   |   |   |   |   |   |   |   |   |   |
| Network Traffic: [Network Connection Creation](https://attack.mitre.org/datasources/DS0029/#Network%20Connection%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Network Traffic: [Network Traffic Content](https://attack.mitre.org/datasources/DS0029/#Network%20Traffic%20Content) |    |   |   |   |   |   |   |   |   |   |   |
| Network Traffic: [Network Traffic Flow](https://attack.mitre.org/datasources/DS0029/#Network%20Traffic%20Flow) |    |   |   |   |   |   |   |   |   |   |   |
| Persona: [Social Media](https://attack.mitre.org/datasources/DS0021/#Social%20Media) |    |   |   |   |   |   |   |   |   |   |   |
| Pod: [Pod Creation](https://attack.mitre.org/datasources/DS0014/#Pod%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Pod: [Pod Enumeration](https://attack.mitre.org/datasources/DS0014/#Pod%20Enumeration) |    |   |   |   |   |   |   |   |   |   |   |
| Pod: [Pod Modification](https://attack.mitre.org/datasources/DS0014/#Pod%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| Process: [OS API Execution](https://attack.mitre.org/datasources/DS0009/#OS%20API%20Execution) |    |   |   |   |   |   |   |   |   |   |   |
| Process: [Process Access](https://attack.mitre.org/datasources/DS0009/#Process%20Access) |    |   |   |   |   |   |   |   |   |   |   |
| Process: [Process Creation](https://attack.mitre.org/datasources/DS0009/#Process%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Process: [Process Metadata](https://attack.mitre.org/datasources/DS0009/#Process%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| Process: [Process Modification](https://attack.mitre.org/datasources/DS0009/#Process%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| Process: [Process Termination](https://attack.mitre.org/datasources/DS0009/#Process%20Termination) |    |   |   |   |   |   |   |   |   |   |   |
| Scheduled Job: [Scheduled Job Creation](https://attack.mitre.org/datasources/DS0003/#Scheduled%20Job%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Scheduled Job: [Scheduled Job Metadata](https://attack.mitre.org/datasources/DS0003/#Scheduled%20Job%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| Scheduled Job: [Scheduled Job Modification](https://attack.mitre.org/datasources/DS0003/#Scheduled%20Job%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| Script: [Script Execution](https://attack.mitre.org/datasources/DS0012/#Script%20Execution) |    |   |   |   |   |   |   |   |   |   |   |
| Sensor Health: [Host Status](https://attack.mitre.org/datasources/DS0013/#Host%20Status) |    |   |   |   |   |   |   |   |   |   |   |
| Service: [Service Creation](https://attack.mitre.org/datasources/DS0019/#Service%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Service: [Service Metadata](https://attack.mitre.org/datasources/DS0019/#Service%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| Service: [Service Modification](https://attack.mitre.org/datasources/DS0019/#Service%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| Snapshot: [Snapshot Creation](https://attack.mitre.org/datasources/DS0020/#Snapshot%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Snapshot: [Snapshot Deletion](https://attack.mitre.org/datasources/DS0020/#Snapshot%20Deletion) |    |   |   |   |   |   |   |   |   |   |   |
| Snapshot: [Snapshot Enumeration](https://attack.mitre.org/datasources/DS0020/#Snapshot%20Enumeration) |    |   |   |   |   |   |   |   |   |   |   |
| Snapshot: [Snapshot Metadata](https://attack.mitre.org/datasources/DS0020/#Snapshot%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| Snapshot: [Snapshot Modification](https://attack.mitre.org/datasources/DS0020/#Snapshot%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| User Account: [User Account Authentication](https://attack.mitre.org/datasources/DS0002/#User%20Account%20Authentication) |    |   |   |   |   |   |   |   |   |   |   |
| User Account: [User Account Creation](https://attack.mitre.org/datasources/DS0002/#User%20Account%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| User Account: [User Account Deletion](https://attack.mitre.org/datasources/DS0002/#User%20Account%20Deletion) |    |   |   |   |   |   |   |   |   |   |   |
| User Account: [User Account Metadata](https://attack.mitre.org/datasources/DS0002/#User%20Account%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| User Account: [User Account Modification](https://attack.mitre.org/datasources/DS0002/#User%20Account%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| Volume: [Volume Creation](https://attack.mitre.org/datasources/DS0034/#Volume%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Volume: [Volume Deletion](https://attack.mitre.org/datasources/DS0034/#Volume%20Deletion) |    |   |   |   |   |   |   |   |   |   |   |
| Volume: [Volume Enumeration](https://attack.mitre.org/datasources/DS0034/#Volume%20Enumeration) |    |   |   |   |   |   |   |   |   |   |   |
| Volume: [Volume Metadata](https://attack.mitre.org/datasources/DS0034/#Volume%20Metadata) |    |   |   |   |   |   |   |   |   |   |   |
| Volume: [Volume Modification](https://attack.mitre.org/datasources/DS0034/#Volume%20Modification) |    |   |   |   |   |   |   |   |   |   |   |
| WMI: [WMI Creation](https://attack.mitre.org/datasources/DS0005/#WMI%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Web Credential: [Web Credential Creation](https://attack.mitre.org/datasources/DS0006/#Web%20Credential%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Web Credential: [Web Credential Usage](https://attack.mitre.org/datasources/DS0006/#Web%20Credential%20Usage) |    |   |   |   |   |   |   |   |   |   |   |
| Windows Registry: [Windows Registry Key Access](https://attack.mitre.org/datasources/DS0024/#Windows%20Registry%20Key%20Access) |    |   |   |   |   |   |   |   |   |   |   |
| Windows Registry: [Windows Registry Key Creation](https://attack.mitre.org/datasources/DS0024/#Windows%20Registry%20Key%20Creation) |    |   |   |   |   |   |   |   |   |   |   |
| Windows Registry: [Windows Registry Key Deletion](https://attack.mitre.org/datasources/DS0024/#Windows%20Registry%20Key%20Deletion) |    |   |   |   |   |   |   |   |   |   |   |
| Windows Registry: [Windows Registry Key Modification](https://attack.mitre.org/datasources/DS0024/#Windows%20Registry%20Key%20Modification) |    |   |   |   |   |   |   |   |   |   |   |

## Mobile

The below mapping from data sources/data components to platforms is created on the information provided by MITRE within the [data source objects](https://attack.mitre.org/datasources/). Also, note that the below is only listing data components that are actually referenced by a technique. Therefore it does not include all data components as referenced in the STIX repository.

**DeTT&CT data sources**

At this moment we do not have any DeTT&CT data sources for Mobile. If there is a need or if you do have a suggestion, we will look into this.
| Data source | Android | iOS | 
| ---- | ---- | ---- |
| Application Vetting: [API Calls](https://attack.mitre.org/datasources/DS0041/#API%20Calls) |  X | X |
| Application Vetting: [Network Communication](https://attack.mitre.org/datasources/DS0041/#Network%20Communication) |  X | X |
| Application Vetting: [Permissions Requests](https://attack.mitre.org/datasources/DS0041/#Permissions%20Requests) |  X | X |
| Application Vetting: [Protected Configuration](https://attack.mitre.org/datasources/DS0041/#Protected%20Configuration) |  X | X |
| Command: [Command Execution](https://attack.mitre.org/datasources/DS0017/#Command%20Execution) |  X | X |
| Network Traffic: [Network Connection Creation](https://attack.mitre.org/datasources/DS0029/#Network%20Connection%20Creation) |  X | X |
| Network Traffic: [Network Traffic Content](https://attack.mitre.org/datasources/DS0029/#Network%20Traffic%20Content) |  X | X |
| Network Traffic: [Network Traffic Flow](https://attack.mitre.org/datasources/DS0029/#Network%20Traffic%20Flow) |  X | X |
| Process: [Process Creation](https://attack.mitre.org/datasources/DS0009/#Process%20Creation) |  X | X |
| Process: [Process Metadata](https://attack.mitre.org/datasources/DS0009/#Process%20Metadata) |  X | X |
| Process: [Process Termination](https://attack.mitre.org/datasources/DS0009/#Process%20Termination) |  X | X |
| Sensor Health: [Host Status](https://attack.mitre.org/datasources/DS0013/#Host%20Status) |  X | X |
| User Interface: [Permissions Request](https://attack.mitre.org/datasources/DS0042/#Permissions%20Request) |  X | X |
| User Interface: [System Notifications](https://attack.mitre.org/datasources/DS0042/#System%20Notifications) |  X | X |
| User Interface: [System Settings](https://attack.mitre.org/datasources/DS0042/#System%20Settings) |  X | X |

## ICS

**Official platform mapping is missing**

An official mapping for ICS sources/data components to platforms is currently missing. Hence it's expected the below platform mapping will improve once available. The current mapping of data sources to platforms is determined in the following automated manner:
- We check for every technique the listed data sources and note that down.
- Besides noting down the data sources, we also take note of the platforms mentioned per technique.
- The above two are combined to produce the final mapping.

**DeTT&CT data sources**

As we do not consider ourselves experts in the field of ICS, we have not included the DeTT&CT data sources. Any help and thus contributions on that matter are very much appreciated. *Possibly, with future developments of ATT&CK ICS, we could automate this part when Detection objects are introduced. However, it is not certain whether this will provide good results.*
| Data source | Control Server | Data Historian | Device Configuration/Parameters | Engineering Workstation | Field Controller/RTU/PLC/IED | Human-Machine Interface | Input/Output Server | Safety Instrumented System/Protection Relay | None | 
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| Application Log Content |  X | X | X | X | X | X | X | X | X |
| Asset Inventory |  X |   | X | X | X | X |   | X |   |
| Command Execution |  X | X |   | X | X | X | X | X |   |
| Device Alarm |  X |   | X | X | X | X | X | X |   |
| Drive Creation |  X | X |   |   |   | X |   |   |   |
| File Access |  X | X |   | X | X | X | X | X |   |
| File Creation |  X | X |   | X |   | X |   |   | X |
| File Deletion |  X |   |   |   | X | X |   | X |   |
| File Metadata |  X | X |   |   | X | X | X | X |   |
| File Modification |  X | X |   | X | X | X |   | X |   |
| Firmware Modification |    |   |   |   | X |   | X | X |   |
| Logon Session Creation |  X | X |   | X | X | X | X | X |   |
| Logon Session Metadata |  X | X |   | X | X | X | X | X |   |
| Module Load |  X |   |   | X |   | X |   |   |   |
| Network Connection Creation |  X |   |   | X |   | X |   |   | X |
| Network Share Access |  X | X |   | X |   | X |   |   |   |
| Network Traffic Content |  X | X | X | X | X | X | X | X | X |
| Network Traffic Flow |  X | X | X | X | X | X | X | X | X |
| OS API Execution |  X | X |   | X | X | X | X | X |   |
| Process Creation |  X | X |   | X | X | X | X | X | X |
| Process History/Live Data |  X |   | X |   | X | X | X | X |   |
| Process Metadata |  X |   |   | X |   | X |   |   |   |
| Process Termination |  X | X | X | X | X | X | X |   |   |
| Process/Event Alarm |    |   | X |   | X |   | X | X |   |
| Scheduled Job Creation |  X |   |   |   |   | X |   |   |   |
| Scheduled Job Modification |  X |   |   |   |   | X |   |   |   |
| Script Execution |  X |   |   | X | X | X | X | X |   |
| Service Creation |  X |   |   |   | X | X |   |   |   |
| Service Metadata |  X | X |   | X |   | X |   |   |   |
| Service Modification |  X |   |   |   |   | X |   |   |   |
| Software |    |   |   |   | X |   |   |   |   |
| User Account Authentication |  X | X |   | X | X | X | X | X |   |
| Windows Registry Key Deletion |    |   |   |   |   | X |   | X |   |
| Windows Registry Key Modification |  X | X |   | X | X | X |   | X |   |