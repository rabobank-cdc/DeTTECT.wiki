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