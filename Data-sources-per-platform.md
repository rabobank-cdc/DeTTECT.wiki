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

An official mapping for ICS sources/data components to platforms is currently missing. Since v14 release of ATT&CK platforms are not being used anymore for ICS. Therefor we cannot generate data source - platform mappings for ICS.

**DeTT&CT data sources**

As we do not consider ourselves experts in the field of ICS, we have not included the DeTT&CT data sources. Any help and thus contributions on that matter are very much appreciated. *Possibly, with future developments of ATT&CK ICS, we could automate this part when Detection objects are introduced. However, it is not certain whether this will provide good results.*