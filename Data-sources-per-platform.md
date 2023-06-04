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
| Active Directory: [Active Directory Credential Request](https://attack.mitre.org/datasources/DS0026/#Active%20Directory%20Credential%20Request) |    | X |   |   |   | X |   |   |   |   |   |
| Active Directory: [Active Directory Object Access](https://attack.mitre.org/datasources/DS0026/#Active%20Directory%20Object%20Access) |    | X |   |   |   | X |   |   |   |   |   |
| Active Directory: [Active Directory Object Creation](https://attack.mitre.org/datasources/DS0026/#Active%20Directory%20Object%20Creation) |    | X |   |   |   | X |   |   |   |   |   |
| Active Directory: [Active Directory Object Deletion](https://attack.mitre.org/datasources/DS0026/#Active%20Directory%20Object%20Deletion) |    | X |   |   |   | X |   |   |   |   |   |
| Active Directory: [Active Directory Object Modification](https://attack.mitre.org/datasources/DS0026/#Active%20Directory%20Object%20Modification) |    | X |   |   |   | X |   |   |   |   |   |
| Application Log: [Application Log Content](https://attack.mitre.org/datasources/DS0015/#Application%20Log%20Content) |    | X | X | X | X |   | X | X | X |   |   |
| Certificate: [Certificate Registration](https://attack.mitre.org/datasources/DS0037/#Certificate%20Registration) |  X |   |   |   |   |   |   |   |   |   |   |
| Cloud Service: [Cloud Service Disable](https://attack.mitre.org/datasources/DS0025/#Cloud%20Service%20Disable) |    |   |   |   | X | X | X | X | X |   |   |
| Cloud Service: [Cloud Service Enumeration](https://attack.mitre.org/datasources/DS0025/#Cloud%20Service%20Enumeration) |    |   |   |   | X | X | X | X | X |   |   |
| Cloud Service: [Cloud Service Metadata](https://attack.mitre.org/datasources/DS0025/#Cloud%20Service%20Metadata) |    |   |   |   | X | X | X | X | X |   |   |
| Cloud Service: [Cloud Service Modification](https://attack.mitre.org/datasources/DS0025/#Cloud%20Service%20Modification) |    |   |   |   | X | X | X | X | X |   |   |
| Cloud Storage: [Cloud Storage Access](https://attack.mitre.org/datasources/DS0010/#Cloud%20Storage%20Access) |    |   |   |   |   |   |   |   | X |   |   |
| Cloud Storage: [Cloud Storage Creation](https://attack.mitre.org/datasources/DS0010/#Cloud%20Storage%20Creation) |    |   |   |   |   |   |   |   | X |   |   |
| Cloud Storage: [Cloud Storage Deletion](https://attack.mitre.org/datasources/DS0010/#Cloud%20Storage%20Deletion) |    |   |   |   |   |   |   |   | X |   |   |
| Cloud Storage: [Cloud Storage Enumeration](https://attack.mitre.org/datasources/DS0010/#Cloud%20Storage%20Enumeration) |    |   |   |   |   |   |   |   | X |   |   |
| Cloud Storage: [Cloud Storage Metadata](https://attack.mitre.org/datasources/DS0010/#Cloud%20Storage%20Metadata) |    |   |   |   |   |   |   |   | X |   |   |
| Cloud Storage: [Cloud Storage Modification](https://attack.mitre.org/datasources/DS0010/#Cloud%20Storage%20Modification) |    |   |   |   |   |   |   |   | X |   |   |
| Command: [Command Execution](https://attack.mitre.org/datasources/DS0017/#Command%20Execution) |    | X | X | X |   |   |   |   |   | X | X |
| Container: [Container Creation](https://attack.mitre.org/datasources/DS0032/#Container%20Creation) |    |   |   |   |   |   |   |   |   |   | X |
| Container: [Container Enumeration](https://attack.mitre.org/datasources/DS0032/#Container%20Enumeration) |    |   |   |   |   |   |   |   |   |   | X |
| Container: [Container Start](https://attack.mitre.org/datasources/DS0032/#Container%20Start) |    |   |   |   |   |   |   |   |   |   | X |
| Domain Name: [Active DNS](https://attack.mitre.org/datasources/DS0038/#Active%20DNS) |  X |   |   |   |   |   |   |   |   |   |   |
| Domain Name: [Domain Registration](https://attack.mitre.org/datasources/DS0038/#Domain%20Registration) |  X |   |   |   |   |   |   |   |   |   |   |
| Domain Name: [Passive DNS](https://attack.mitre.org/datasources/DS0038/#Passive%20DNS) |  X |   |   |   |   |   |   |   |   |   |   |
| Drive: [Drive Access](https://attack.mitre.org/datasources/DS0016/#Drive%20Access) |    | X | X | X |   |   |   |   |   |   |   |
| Drive: [Drive Creation](https://attack.mitre.org/datasources/DS0016/#Drive%20Creation) |    | X | X | X |   |   |   |   |   |   |   |
| Drive: [Drive Modification](https://attack.mitre.org/datasources/DS0016/#Drive%20Modification) |    | X | X | X |   |   |   |   |   |   |   |
| Driver: [Driver Load](https://attack.mitre.org/datasources/DS0027/#Driver%20Load) |    | X | X | X |   |   |   |   |   |   |   |
| Driver: [Driver Metadata](https://attack.mitre.org/datasources/DS0027/#Driver%20Metadata) |    | X | X | X |   |   |   |   |   |   |   |
| File: [File Access](https://attack.mitre.org/datasources/DS0022/#File%20Access) |    | X | X | X |   |   |   |   |   | X |   |
| File: [File Creation](https://attack.mitre.org/datasources/DS0022/#File%20Creation) |    | X | X | X |   |   |   |   |   | X |   |
| File: [File Deletion](https://attack.mitre.org/datasources/DS0022/#File%20Deletion) |    | X | X | X |   |   |   |   |   | X |   |
| File: [File Metadata](https://attack.mitre.org/datasources/DS0022/#File%20Metadata) |    | X | X | X |   |   |   |   |   | X |   |
| File: [File Modification](https://attack.mitre.org/datasources/DS0022/#File%20Modification) |    | X | X | X |   |   |   |   |   | X |   |
| Firewall: [Firewall Disable](https://attack.mitre.org/datasources/DS0018/#Firewall%20Disable) |    | X | X | X | X | X | X | X | X |   |   |
| Firewall: [Firewall Enumeration](https://attack.mitre.org/datasources/DS0018/#Firewall%20Enumeration) |    | X | X | X | X | X | X | X | X |   |   |
| Firewall: [Firewall Metadata](https://attack.mitre.org/datasources/DS0018/#Firewall%20Metadata) |    | X | X | X | X | X | X | X | X |   |   |
| Firewall: [Firewall Rule Modification](https://attack.mitre.org/datasources/DS0018/#Firewall%20Rule%20Modification) |    | X | X | X | X | X | X | X | X |   |   |
| Firmware: [Firmware Modification](https://attack.mitre.org/datasources/DS0001/#Firmware%20Modification) |    | X | X | X |   |   |   |   |   |   |   |
| Group: [Group Enumeration](https://attack.mitre.org/datasources/DS0036/#Group%20Enumeration) |    | X |   |   | X | X | X | X | X |   |   |
| Group: [Group Metadata](https://attack.mitre.org/datasources/DS0036/#Group%20Metadata) |    | X |   |   | X | X | X | X | X |   |   |
| Group: [Group Modification](https://attack.mitre.org/datasources/DS0036/#Group%20Modification) |    | X |   |   | X | X | X | X | X |   |   |
| Image: [Image Creation](https://attack.mitre.org/datasources/DS0007/#Image%20Creation) |    |   |   |   |   |   |   |   | X |   |   |
| Image: [Image Deletion](https://attack.mitre.org/datasources/DS0007/#Image%20Deletion) |    |   |   |   |   |   |   |   | X |   |   |
| Image: [Image Metadata](https://attack.mitre.org/datasources/DS0007/#Image%20Metadata) |    |   |   |   |   |   |   |   | X |   |   |
| Image: [Image Modification](https://attack.mitre.org/datasources/DS0007/#Image%20Modification) |    |   |   |   |   |   |   |   | X |   |   |
| Instance: [Instance Creation](https://attack.mitre.org/datasources/DS0030/#Instance%20Creation) |    |   |   |   |   |   |   |   | X |   |   |
| Instance: [Instance Deletion](https://attack.mitre.org/datasources/DS0030/#Instance%20Deletion) |    |   |   |   |   |   |   |   | X |   |   |
| Instance: [Instance Enumeration](https://attack.mitre.org/datasources/DS0030/#Instance%20Enumeration) |    |   |   |   |   |   |   |   | X |   |   |
| Instance: [Instance Metadata](https://attack.mitre.org/datasources/DS0030/#Instance%20Metadata) |    |   |   |   |   |   |   |   | X |   |   |
| Instance: [Instance Modification](https://attack.mitre.org/datasources/DS0030/#Instance%20Modification) |    |   |   |   |   |   |   |   | X |   |   |
| Instance: [Instance Start](https://attack.mitre.org/datasources/DS0030/#Instance%20Start) |    |   |   |   |   |   |   |   | X |   |   |
| Instance: [Instance Stop](https://attack.mitre.org/datasources/DS0030/#Instance%20Stop) |    |   |   |   |   |   |   |   | X |   |   |
| Internet Scan: [Response Content](https://attack.mitre.org/datasources/DS0035/#Response%20Content) |  X |   |   |   |   |   |   |   |   |   |   |
| Internet Scan: [Response Metadata](https://attack.mitre.org/datasources/DS0035/#Response%20Metadata) |  X |   |   |   |   |   |   |   |   |   |   |
| Kernel: [Kernel Module Load](https://attack.mitre.org/datasources/DS0008/#Kernel%20Module%20Load) |    |   | X | X |   |   |   |   |   |   |   |
| Logon Session: [Logon Session Creation](https://attack.mitre.org/datasources/DS0028/#Logon%20Session%20Creation) |    | X | X | X | X | X | X | X | X |   |   |
| Logon Session: [Logon Session Metadata](https://attack.mitre.org/datasources/DS0028/#Logon%20Session%20Metadata) |    | X | X | X | X | X | X | X | X |   |   |
| Malware Repository: [Malware Content](https://attack.mitre.org/datasources/DS0004/#Malware%20Content) |  X |   |   |   |   |   |   |   |   |   |   |
| Malware Repository: [Malware Metadata](https://attack.mitre.org/datasources/DS0004/#Malware%20Metadata) |  X |   |   |   |   |   |   |   |   |   |   |
| Module: [Module Load](https://attack.mitre.org/datasources/DS0011/#Module%20Load) |    | X | X | X |   |   |   |   |   |   |   |
| Named Pipe: [Named Pipe Metadata](https://attack.mitre.org/datasources/DS0023/#Named%20Pipe%20Metadata) |    | X | X | X |   |   |   |   |   |   |   |
| Network Share: [Network Share Access](https://attack.mitre.org/datasources/DS0033/#Network%20Share%20Access) |    | X | X | X |   |   |   |   |   |   |   |
| Network Traffic: [Network Connection Creation](https://attack.mitre.org/datasources/DS0029/#Network%20Connection%20Creation) |    | X | X | X |   |   |   |   | X |   |   |
| Network Traffic: [Network Traffic Content](https://attack.mitre.org/datasources/DS0029/#Network%20Traffic%20Content) |    | X | X | X |   |   |   |   | X |   |   |
| Network Traffic: [Network Traffic Flow](https://attack.mitre.org/datasources/DS0029/#Network%20Traffic%20Flow) |    | X | X | X |   |   |   |   | X |   |   |
| Persona: [Social Media](https://attack.mitre.org/datasources/DS0021/#Social%20Media) |  X |   |   |   |   |   |   |   |   |   |   |
| Pod: [Pod Creation](https://attack.mitre.org/datasources/DS0014/#Pod%20Creation) |    |   |   |   |   |   |   |   |   |   | X |
| Pod: [Pod Enumeration](https://attack.mitre.org/datasources/DS0014/#Pod%20Enumeration) |    |   |   |   |   |   |   |   |   |   | X |
| Pod: [Pod Modification](https://attack.mitre.org/datasources/DS0014/#Pod%20Modification) |    |   |   |   |   |   |   |   |   |   | X |
| Process: [OS API Execution](https://attack.mitre.org/datasources/DS0009/#OS%20API%20Execution) |    | X | X | X |   |   |   |   |   |   |   |
| Process: [Process Access](https://attack.mitre.org/datasources/DS0009/#Process%20Access) |    | X | X | X |   |   |   |   |   |   |   |
| Process: [Process Creation](https://attack.mitre.org/datasources/DS0009/#Process%20Creation) |    | X | X | X |   |   |   |   |   |   |   |
| Process: [Process Metadata](https://attack.mitre.org/datasources/DS0009/#Process%20Metadata) |    | X | X | X |   |   |   |   |   |   |   |
| Process: [Process Modification](https://attack.mitre.org/datasources/DS0009/#Process%20Modification) |    | X | X | X |   |   |   |   |   |   |   |
| Process: [Process Termination](https://attack.mitre.org/datasources/DS0009/#Process%20Termination) |    | X | X | X |   |   |   |   |   |   |   |
| Scheduled Job: [Scheduled Job Creation](https://attack.mitre.org/datasources/DS0003/#Scheduled%20Job%20Creation) |    | X | X | X |   |   |   |   |   |   | X |
| Scheduled Job: [Scheduled Job Metadata](https://attack.mitre.org/datasources/DS0003/#Scheduled%20Job%20Metadata) |    | X | X | X |   |   |   |   |   |   | X |
| Scheduled Job: [Scheduled Job Modification](https://attack.mitre.org/datasources/DS0003/#Scheduled%20Job%20Modification) |    | X | X | X |   |   |   |   |   |   | X |
| Script: [Script Execution](https://attack.mitre.org/datasources/DS0012/#Script%20Execution) |    | X |   |   |   |   |   |   |   |   |   |
| Sensor Health: [Host Status](https://attack.mitre.org/datasources/DS0013/#Host%20Status) |    | X | X | X |   |   |   |   |   |   |   |
| Service: [Service Creation](https://attack.mitre.org/datasources/DS0019/#Service%20Creation) |    | X | X | X |   |   |   |   |   |   |   |
| Service: [Service Metadata](https://attack.mitre.org/datasources/DS0019/#Service%20Metadata) |    | X | X | X |   |   |   |   |   |   |   |
| Service: [Service Modification](https://attack.mitre.org/datasources/DS0019/#Service%20Modification) |    | X | X | X |   |   |   |   |   |   |   |
| Snapshot: [Snapshot Creation](https://attack.mitre.org/datasources/DS0020/#Snapshot%20Creation) |    |   |   |   |   |   |   |   | X |   |   |
| Snapshot: [Snapshot Deletion](https://attack.mitre.org/datasources/DS0020/#Snapshot%20Deletion) |    |   |   |   |   |   |   |   | X |   |   |
| Snapshot: [Snapshot Enumeration](https://attack.mitre.org/datasources/DS0020/#Snapshot%20Enumeration) |    |   |   |   |   |   |   |   | X |   |   |
| Snapshot: [Snapshot Metadata](https://attack.mitre.org/datasources/DS0020/#Snapshot%20Metadata) |    |   |   |   |   |   |   |   | X |   |   |
| Snapshot: [Snapshot Modification](https://attack.mitre.org/datasources/DS0020/#Snapshot%20Modification) |    |   |   |   |   |   |   |   | X |   |   |
| User Account: [User Account Authentication](https://attack.mitre.org/datasources/DS0002/#User%20Account%20Authentication) |    | X | X | X | X | X | X | X | X |   | X |
| User Account: [User Account Creation](https://attack.mitre.org/datasources/DS0002/#User%20Account%20Creation) |    | X | X | X | X | X | X | X | X |   | X |
| User Account: [User Account Deletion](https://attack.mitre.org/datasources/DS0002/#User%20Account%20Deletion) |    | X | X | X | X | X | X | X | X |   | X |
| User Account: [User Account Metadata](https://attack.mitre.org/datasources/DS0002/#User%20Account%20Metadata) |    | X | X | X | X | X | X | X | X |   | X |
| User Account: [User Account Modification](https://attack.mitre.org/datasources/DS0002/#User%20Account%20Modification) |    | X | X | X | X | X | X | X | X |   | X |
| Volume: [Volume Creation](https://attack.mitre.org/datasources/DS0034/#Volume%20Creation) |    | X | X | X |   |   |   |   | X |   |   |
| Volume: [Volume Deletion](https://attack.mitre.org/datasources/DS0034/#Volume%20Deletion) |    | X | X | X |   |   |   |   | X |   |   |
| Volume: [Volume Enumeration](https://attack.mitre.org/datasources/DS0034/#Volume%20Enumeration) |    | X | X | X |   |   |   |   | X |   |   |
| Volume: [Volume Metadata](https://attack.mitre.org/datasources/DS0034/#Volume%20Metadata) |    | X | X | X |   |   |   |   | X |   |   |
| Volume: [Volume Modification](https://attack.mitre.org/datasources/DS0034/#Volume%20Modification) |    | X | X | X |   |   |   |   | X |   |   |
| WMI: [WMI Creation](https://attack.mitre.org/datasources/DS0005/#WMI%20Creation) |    | X |   |   |   |   |   |   |   |   |   |
| Web Credential: [Web Credential Creation](https://attack.mitre.org/datasources/DS0006/#Web%20Credential%20Creation) |    | X | X | X | X | X | X | X |   |   |   |
| Web Credential: [Web Credential Usage](https://attack.mitre.org/datasources/DS0006/#Web%20Credential%20Usage) |    | X | X | X | X | X | X | X |   |   |   |
| Windows Registry: [Windows Registry Key Access](https://attack.mitre.org/datasources/DS0024/#Windows%20Registry%20Key%20Access) |    | X |   |   |   |   |   |   |   |   |   |
| Windows Registry: [Windows Registry Key Creation](https://attack.mitre.org/datasources/DS0024/#Windows%20Registry%20Key%20Creation) |    | X |   |   |   |   |   |   |   |   |   |
| Windows Registry: [Windows Registry Key Deletion](https://attack.mitre.org/datasources/DS0024/#Windows%20Registry%20Key%20Deletion) |    | X |   |   |   |   |   |   |   |   |   |
| Windows Registry: [Windows Registry Key Modification](https://attack.mitre.org/datasources/DS0024/#Windows%20Registry%20Key%20Modification) |    | X |   |   |   |   |   |   |   |   |   |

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