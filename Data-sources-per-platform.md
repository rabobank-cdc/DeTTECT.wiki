**Content:**
- [Enterprise](#enterprise)
- [Mobile](#mobile)
- [ICS](#ics)


## Enterprise
The below mapping from data sources/data components to platforms is created on the information provided by MITRE within the [data source objects](https://attack.mitre.org/datasources/). Also, note that the below is only listing data components that are actually referenced by a technique. Therefore it does not include all data components as referenced in the STIX repository.

| Data source | PRE | Windows | macOS | Linux | Office Suite | Identity Provider | SaaS | IaaS | Network Devices | Containers | ESXi | 
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| [DHCP](DeTT&CT-data-sources#DHCP) *[DeTT&CT data source]* |    | X | X | X |   |   |   |   |   |   |   |
| [Email](DeTT&CT-data-sources#Email) *[DeTT&CT data source]* |    | X | X | X | X |   | X |   |   |   |   |
| [Internal DNS](DeTT&CT-data-sources#Internal-DNS) *[DeTT&CT data source]* |    | X | X | X |   |   |   | X | X | X |   |
| [Web](DeTT&CT-data-sources#Web) *[DeTT&CT data source]* |    | X | X | X | X |   | X | X | X | X |   |
| [Active DNS](https://attack.mitre.org/datacomponents/DC0103/#Active%20DNS) |  X |   |   |   |   |   |   |   |   |   |   |
| [Active Directory Credential Request](https://attack.mitre.org/datacomponents/DC0084/#Active%20Directory%20Credential%20Request) |    | X |   | X |   |   |   |   |   |   |   |
| [Active Directory Object Access](https://attack.mitre.org/datacomponents/DC0071/#Active%20Directory%20Object%20Access) |    | X |   |   |   |   |   |   |   |   |   |
| [Active Directory Object Creation](https://attack.mitre.org/datacomponents/DC0087/#Active%20Directory%20Object%20Creation) |    | X |   |   |   | X |   | X |   |   |   |
| [Active Directory Object Deletion](https://attack.mitre.org/datacomponents/DC0068/#Active%20Directory%20Object%20Deletion) |    | X |   |   |   |   |   |   |   |   |   |
| [Active Directory Object Modification](https://attack.mitre.org/datacomponents/DC0066/#Active%20Directory%20Object%20Modification) |    | X |   |   | X | X | X |   |   |   | X |
| [Application Log Content](https://attack.mitre.org/datacomponents/DC0038/#Application%20Log%20Content) |  X | X | X | X | X | X | X | X | X | X | X |
| [Certificate Registration](https://attack.mitre.org/datacomponents/DC0093/#Certificate%20Registration) |  X |   |   |   |   |   |   |   |   |   |   |
| [Cloud Service Disable](https://attack.mitre.org/datacomponents/DC0090/#Cloud%20Service%20Disable) |    |   |   |   |   |   | X | X |   |   |   |
| [Cloud Service Enumeration](https://attack.mitre.org/data-components/DC0083/#Cloud%20Service%20Enumeration) |    |   |   |   | X | X | X | X |   |   |   |
| [Cloud Service Metadata](https://attack.mitre.org/datacomponents/DC0070/#Cloud%20Service%20Metadata) |    | X |   |   | X | X | X | X |   |   |   |
| [Cloud Service Modification](https://attack.mitre.org/datacomponents/DC0069/#Cloud%20Service%20Modification) |    |   |   |   | X | X | X | X |   |   |   |
| [Cloud Storage Access](https://attack.mitre.org/datacomponents/DC0025/#Cloud%20Storage%20Access) |    | X |   |   | X |   | X | X |   |   |   |
| [Cloud Storage Creation](https://attack.mitre.org/datacomponents/DC0024/#Cloud%20Storage%20Creation) |    |   |   |   |   |   |   | X |   |   |   |
| [Cloud Storage Deletion](https://attack.mitre.org/datacomponents/DC0022/#Cloud%20Storage%20Deletion) |    |   |   |   |   |   |   | X |   |   |   |
| [Cloud Storage Enumeration](https://attack.mitre.org/datacomponents/DC0017/#Cloud%20Storage%20Enumeration) |    |   |   |   |   |   |   | X |   |   |   |
| [Cloud Storage Metadata](https://attack.mitre.org/datacomponents/DC0027/#Cloud%20Storage%20Metadata) |    |   |   |   | X |   | X | X |   |   |   |
| [Cloud Storage Modification](https://attack.mitre.org/datacomponents/DC0023/#Cloud%20Storage%20Modification) |    |   |   |   | X |   | X | X |   |   |   |
| [Command Execution](https://attack.mitre.org/datacomponents/DC0064/#Command%20Execution) |    | X | X | X | X | X | X | X | X | X | X |
| [Container Creation](https://attack.mitre.org/datacomponents/DC0072/#Container%20Creation) |    |   |   | X |   |   |   |   |   | X |   |
| [Container Enumeration](https://attack.mitre.org/datacomponents/DC0091/#Container%20Enumeration) |    |   |   |   |   |   |   |   |   | X |   |
| [Container Start](https://attack.mitre.org/datacomponents/DC0077/#Container%20Start) |    |   |   | X |   |   |   |   |   | X |   |
| [Domain Registration](https://attack.mitre.org/datacomponents/DC0101/#Domain%20Registration) |  X | X |   |   |   |   |   |   |   |   | X |
| [Drive Access](https://attack.mitre.org/datacomponents/DC0054/#Drive%20Access) |    | X | X | X |   |   |   |   |   |   |   |
| [Drive Creation](https://attack.mitre.org/datacomponents/DC0042/#Drive%20Creation) |    | X | X | X |   |   |   |   |   |   |   |
| [Drive Modification](https://attack.mitre.org/datacomponents/DC0046/#Drive%20Modification) |    | X | X | X |   |   |   |   | X |   |   |
| [Driver Load](https://attack.mitre.org/datacomponents/DC0079/#Driver%20Load) |    | X |   | X |   |   |   |   |   |   |   |
| [Driver Metadata](https://attack.mitre.org/datacomponents/DC0074/#Driver%20Metadata) |    |   | X |   |   |   |   |   |   |   |   |
| [File Access](https://attack.mitre.org/datacomponents/DC0055/#File%20Access) |    | X | X | X | X |   | X | X |   | X | X |
| [File Creation](https://attack.mitre.org/datacomponents/DC0039/#File%20Creation) |    | X | X | X |   |   | X | X | X |   | X |
| [File Deletion](https://attack.mitre.org/datacomponents/DC0040/#File%20Deletion) |    | X | X | X |   |   |   |   |   | X | X |
| [File Metadata](https://attack.mitre.org/datacomponents/DC0059/#File%20Metadata) |    | X | X | X |   |   | X |   | X | X | X |
| [File Modification](https://attack.mitre.org/datacomponents/DC0061/#File%20Modification) |    | X | X | X | X |   |   | X | X | X | X |
| [Firewall Disable](https://attack.mitre.org/datacomponents/DC0043/#Firewall%20Disable) |    |   |   |   |   |   |   | X |   |   | X |
| [Firewall Rule Modification](https://attack.mitre.org/datacomponents/DC0051/#Firewall%20Rule%20Modification) |    | X |   | X |   |   |   | X | X |   | X |
| [Firmware Modification](https://attack.mitre.org/datacomponents/DC0004/#Firmware%20Modification) |    | X | X | X |   |   |   |   | X |   |   |
| [Group Enumeration](https://attack.mitre.org/data-components/DC0099/#Group%20Enumeration) |    | X |   |   |   |   | X | X |   |   |   |
| [Group Metadata](https://attack.mitre.org/datacomponents/DC0105/#Group%20Metadata) |    |   |   |   | X |   |   |   |   |   |   |
| [Group Modification](https://attack.mitre.org/datacomponents/DC0094/#Group%20Modification) |    |   |   |   | X |   |   |   |   |   |   |
| [Host Status](https://attack.mitre.org/datacomponents/DC0018/#Host%20Status) |    | X | X | X |   |   |   | X | X | X | X |
| [Image Creation](https://attack.mitre.org/datacomponents/DC0015/#Image%20Creation) |    |   |   | X |   |   |   | X |   | X |   |
| [Image Metadata](https://attack.mitre.org/datacomponents/DC0028/#Image%20Metadata) |    |   |   |   |   |   |   |   |   | X | X |
| [Image Modification](https://attack.mitre.org/datacomponents/DC0036/#Image%20Modification) |    |   |   |   |   |   |   | X |   | X |   |
| [Instance Creation](https://attack.mitre.org/datacomponents/DC0076/#Instance%20Creation) |    | X |   |   |   |   |   | X |   |   |   |
| [Instance Deletion](https://attack.mitre.org/datacomponents/DC0081/#Instance%20Deletion) |    |   |   |   |   |   |   | X |   |   |   |
| [Instance Enumeration](https://attack.mitre.org/datacomponents/DC0075/#Instance%20Enumeration) |    |   |   |   |   |   |   | X |   |   |   |
| [Instance Metadata](https://attack.mitre.org/datacomponents/DC0086/#Instance%20Metadata) |    |   |   |   |   |   |   | X |   |   |   |
| [Instance Modification](https://attack.mitre.org/datacomponents/DC0073/#Instance%20Modification) |    |   |   |   |   |   |   | X |   |   |   |
| [Instance Start](https://attack.mitre.org/datacomponents/DC0080/#Instance%20Start) |    | X |   |   |   |   |   | X |   |   |   |
| [Instance Stop](https://attack.mitre.org/datacomponents/DC0089/#Instance%20Stop) |    |   |   |   |   |   |   | X |   |   |   |
| [Kernel Module Load](https://attack.mitre.org/datacomponents/DC0031/#Kernel%20Module%20Load) |    |   | X |   |   |   |   |   |   |   | X |
| [Logon Session Creation](https://attack.mitre.org/datacomponents/DC0067/#Logon%20Session%20Creation) |    | X | X | X | X | X | X | X | X | X | X |
| [Logon Session Metadata](https://attack.mitre.org/datacomponents/DC0088/#Logon%20Session%20Metadata) |    | X | X | X | X | X | X | X |   | X | X |
| [Malware Content](https://attack.mitre.org/datacomponents/DC0011/#Malware%20Content) |  X |   |   |   |   |   |   |   |   |   |   |
| [Malware Metadata](https://attack.mitre.org/datacomponents/DC0003/#Malware%20Metadata) |  X |   |   |   |   |   |   |   |   |   |   |
| [Module Load](https://attack.mitre.org/data-components/DC0016/#Module%20Load) |    | X | X | X | X |   |   |   | X |   | X |
| [Named Pipe Metadata](https://attack.mitre.org/datacomponents/DC0048/#Named%20Pipe%20Metadata) |    | X | X |   |   |   |   |   |   |   |   |
| [Network Connection Creation](https://attack.mitre.org/datacomponents/DC0082/#Network%20Connection%20Creation) |    | X | X | X |   |   |   | X | X | X | X |
| [Network Share Access](https://attack.mitre.org/datacomponents/DC0102/#Network%20Share%20Access) |    | X |   | X |   |   | X |   |   |   |   |
| [Network Traffic Content](https://attack.mitre.org/datacomponents/DC0085/#Network%20Traffic%20Content) |  X | X | X | X | X |   | X | X | X | X | X |
| [Network Traffic Flow](https://attack.mitre.org/data-components/DC0078/#Network%20Traffic%20Flow) |  X | X | X | X |   |   | X | X | X | X | X |
| [OS API Execution](https://attack.mitre.org/datacomponents/DC0021/#OS%20API%20Execution) |    | X | X | X |   |   |   | X | X |   | X |
| [Passive DNS](https://attack.mitre.org/datacomponents/DC0096/#Passive%20DNS) |  X |   |   |   |   |   |   |   |   |   |   |
| [Pod Creation](https://attack.mitre.org/datacomponents/DC0019/#Pod%20Creation) |    |   |   |   |   |   |   |   |   | X |   |
| [Pod Enumeration](https://attack.mitre.org/datacomponents/DC0037/#Pod%20Enumeration) |    |   |   |   |   |   |   |   |   | X |   |
| [Process Access](https://attack.mitre.org/data-components/DC0035/#Process%20Access) |    | X | X | X |   |   |   |   |   |   |   |
| [Process Creation](https://attack.mitre.org/data-components/DC0032/#Process%20Creation) |    | X | X | X | X |   |   | X |   | X | X |
| [Process Metadata](https://attack.mitre.org/datacomponents/DC0034/#Process%20Metadata) |    | X | X | X |   |   |   | X | X | X | X |
| [Process Modification](https://attack.mitre.org/datacomponents/DC0020/#Process%20Modification) |    | X | X | X |   |   |   |   |   |   |   |
| [Process Termination](https://attack.mitre.org/datacomponents/DC0033/#Process%20Termination) |    | X | X | X |   |   |   |   |   | X | X |
| [Response Content](https://attack.mitre.org/datacomponents/DC0104/#Response%20Content) |  X |   | X |   |   |   |   |   |   |   |   |
| [Response Metadata](https://attack.mitre.org/datacomponents/DC0106/#Response%20Metadata) |  X |   |   | X |   |   |   |   |   |   |   |
| [Scheduled Job Creation](https://attack.mitre.org/data-components/DC0001/#Scheduled%20Job%20Creation) |    | X | X | X |   |   |   |   |   | X | X |
| [Scheduled Job Metadata](https://attack.mitre.org/datacomponents/DC0005/#Scheduled%20Job%20Metadata) |    | X | X | X |   |   |   |   |   |   | X |
| [Scheduled Job Modification](https://attack.mitre.org/datacomponents/DC0012/#Scheduled%20Job%20Modification) |    | X |   | X | X |   |   |   |   |   |   |
| [Script Execution](https://attack.mitre.org/datacomponents/DC0029/#Script%20Execution) |    | X | X | X | X |   |   | X | X |   | X |
| [Service Creation](https://attack.mitre.org/datacomponents/DC0060/#Service%20Creation) |    | X | X | X |   |   |   |   |   | X |   |
| [Service Metadata](https://attack.mitre.org/datacomponents/DC0041/#Service%20Metadata) |    | X | X | X |   |   |   |   | X | X | X |
| [Service Modification](https://attack.mitre.org/datacomponents/DC0065/#Service%20Modification) |    | X |   |   |   |   |   |   |   |   | X |
| [Snapshot Creation](https://attack.mitre.org/datacomponents/DC0057/#Snapshot%20Creation) |    |   |   |   |   |   |   | X |   |   | X |
| [Snapshot Deletion](https://attack.mitre.org/datacomponents/DC0049/#Snapshot%20Deletion) |    |   |   |   |   |   |   | X |   |   | X |
| [Snapshot Metadata](https://attack.mitre.org/datacomponents/DC0062/#Snapshot%20Metadata) |    |   |   |   |   |   |   | X |   |   |   |
| [Snapshot Modification](https://attack.mitre.org/datacomponents/DC0058/#Snapshot%20Modification) |    |   |   |   |   |   |   | X |   |   |   |
| [Social Media](https://attack.mitre.org/datacomponents/DC0052/#Social%20Media) |  X |   |   |   |   |   |   |   |   |   |   |
| [User Account Authentication](https://attack.mitre.org/datacomponents/DC0002/#User%20Account%20Authentication) |    | X | X | X | X | X | X | X | X | X | X |
| [User Account Creation](https://attack.mitre.org/datacomponents/DC0014/#User%20Account%20Creation) |    | X |   | X | X | X | X | X | X | X |   |
| [User Account Deletion](https://attack.mitre.org/datacomponents/DC0009/#User%20Account%20Deletion) |    | X |   |   | X |   |   |   |   |   | X |
| [User Account Metadata](https://attack.mitre.org/data-components/DC0013/#User%20Account%20Metadata) |    | X | X | X | X | X | X | X |   | X | X |
| [User Account Modification](https://attack.mitre.org/datacomponents/DC0010/#User%20Account%20Modification) |    | X | X | X | X | X | X | X |   | X |   |
| [Volume Creation](https://attack.mitre.org/datacomponents/DC0097/#Volume%20Creation) |    | X |   |   |   |   |   | X |   |   |   |
| [Volume Deletion](https://attack.mitre.org/datacomponents/DC0098/#Volume%20Deletion) |    |   |   |   |   |   |   | X |   |   | X |
| [Volume Modification](https://attack.mitre.org/datacomponents/DC0092/#Volume%20Modification) |    |   |   |   |   |   |   | X |   | X |   |
| [WMI Creation](https://attack.mitre.org/datacomponents/DC0008/#WMI%20Creation) |    | X |   |   |   |   |   |   |   |   |   |
| [Web Credential Creation](https://attack.mitre.org/datacomponents/DC0006/#Web%20Credential%20Creation) |    | X |   |   | X | X | X | X |   |   |   |
| [Web Credential Usage](https://attack.mitre.org/datacomponents/DC0007/#Web%20Credential%20Usage) |    |   | X |   | X | X | X | X |   | X |   |
| [Windows Registry Key Access](https://attack.mitre.org/datacomponents/DC0050/#Windows%20Registry%20Key%20Access) |    | X |   |   |   |   |   |   |   |   |   |
| [Windows Registry Key Creation](https://attack.mitre.org/datacomponents/DC0056/#Windows%20Registry%20Key%20Creation) |    | X |   |   |   |   |   |   |   |   |   |
| [Windows Registry Key Modification](https://attack.mitre.org/data-components/DC0063/#Windows%20Registry%20Key%20Modification) |    | X | X |   | X |   |   |   |   |   |   |

## Mobile

The below mapping from data sources/data components to platforms is created on the information provided by MITRE within the [data source objects](https://attack.mitre.org/datasources/). Also, note that the below is only listing data components that are actually referenced by a technique. Therefore it does not include all data components as referenced in the STIX repository.

At this moment we do not have any DeTT&CT data sources for Mobile. If there is a need or if you do have a suggestion, we will look into this.
| Data source | Android | iOS | 
| ---- | ---- | ---- |
| [API Calls](https://attack.mitre.org/data-components/DC0112/#API%20Calls) |  X | X |
| [Application Assets](https://attack.mitre.org/data-components/DC0119/#Application%20Assets) |    | X |
| [Application Log Content](https://attack.mitre.org/datacomponents/DC0038/#Application%20Log%20Content) |  X | X |
| [Application Permission](https://attack.mitre.org/datacomponents/DC0114/#Application%20Permission) |  X | X |
| [Application State](https://attack.mitre.org/datacomponents/DC0123/#Application%20State) |  X | X |
| [Cloud Service Enumeration](https://attack.mitre.org/data-components/DC0083/#Cloud%20Service%20Enumeration) |  X | X |
| [Command Execution](https://attack.mitre.org/datacomponents/DC0064/#Command%20Execution) |  X | X |
| [File Access](https://attack.mitre.org/datacomponents/DC0055/#File%20Access) |  X | X |
| [File Creation](https://attack.mitre.org/datacomponents/DC0039/#File%20Creation) |  X | X |
| [File Deletion](https://attack.mitre.org/datacomponents/DC0040/#File%20Deletion) |  X |   |
| [File Metadata](https://attack.mitre.org/datacomponents/DC0059/#File%20Metadata) |  X |   |
| [File Modification](https://attack.mitre.org/datacomponents/DC0061/#File%20Modification) |  X | X |
| [Host Status](https://attack.mitre.org/datacomponents/DC0018/#Host%20Status) |  X | X |
| [Module Load](https://attack.mitre.org/data-components/DC0016/#Module%20Load) |  X | X |
| [Network Communication](https://attack.mitre.org/data-components/DC0113/#Network%20Communication) |  X | X |
| [Network Connection Creation](https://attack.mitre.org/datacomponents/DC0082/#Network%20Connection%20Creation) |  X | X |
| [Network Traffic Content](https://attack.mitre.org/datacomponents/DC0085/#Network%20Traffic%20Content) |  X | X |
| [Network Traffic Flow](https://attack.mitre.org/data-components/DC0078/#Network%20Traffic%20Flow) |  X | X |
| [OS API Execution](https://attack.mitre.org/datacomponents/DC0021/#OS%20API%20Execution) |  X | X |
| [Permissions Request](https://attack.mitre.org/datacomponents/DC0116/#Permissions%20Request) |  X | X |
| [Process Access](https://attack.mitre.org/data-components/DC0035/#Process%20Access) |  X | X |
| [Process Creation](https://attack.mitre.org/data-components/DC0032/#Process%20Creation) |  X | X |
| [Protected Configuration](https://attack.mitre.org/data-components/DC0115/#Protected%20Configuration) |  X | X |
| [Scheduled Job Creation](https://attack.mitre.org/data-components/DC0001/#Scheduled%20Job%20Creation) |  X | X |
| [System Notifications](https://attack.mitre.org/data-components/DC0117/#System%20Notifications) |  X | X |
| [System Settings](https://attack.mitre.org/data-components/DC0118/#System%20Settings) |  X | X |
| [User Account Authentication](https://attack.mitre.org/datacomponents/DC0002/#User%20Account%20Authentication) |  X | X |

## ICS

**Official platform mapping is missing**

An official mapping for ICS sources/data components to platforms is currently missing. Since v14 release of ATT&CK platforms are not being used anymore for ICS. Therefor we cannot generate data source - platform mappings for ICS.

As we do not consider ourselves experts in the field of ICS, we have not included the DeTT&CT data sources. Any help and thus contributions on that matter are very much appreciated. *Possibly, with future developments of ATT&CK ICS, we could automate this part when Detection objects are introduced. However, it is not certain whether this will provide good results.*