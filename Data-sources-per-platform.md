Please note the following regarding the mapping of data sources to platforms:
- This mapping is not part of ATT&CK, we created this for DeTT&CT to allow more accurate automatic scoring of visibility coverage (i.e. based on the number of available data sources).
- Some data sources are applicable to a platform, even though there are no ATT&CK techniques for that platform which list that particular data source. These specific mappings do not affect the automatic scoring of visibility, but for completeness we did also map those.
  - For example, "Disk forensics" which is, at the time of writing, part of the technique "T1542.002/Component Firmware" that only mentions the platform Windows. We did however, marked that data source to also apply to Linux and macOS.

Please let us know when you have any feedback that could further improve this mapping. Customising the mapping is possible by changing the Python dictionary `DATA_SOURCES` within the file `constants.py`.

| Data source                        | Windows | Linux | PRE | macOS | AWS | Azure | Azure AD | Office 365 | GCP | SaaS | Network |
|------------------------------------|---------|-------|-----|-------|-----|-------|----------|------------|-----|------|---------|
| Access tokens                      |  X      |       |     |       |     |       |          |            |     |      |         |
| Anti-virus                         |  X      |  X    |     |  X    |  X  |  X    |          |  X         |  X  |  X   |         |
| API monitoring                     |  X      |  X    |     |  X    |  X  |  X    |  X       |  X         |  X  |  X   |         |
| Application logs                   |  X      |  X    |     |  X    |  X  |  X    |          |            |  X  |  X   |         |
| Asset management                   |  X      |  X    |     |  X    |  X  |  X    |          |            |  X  |      |         |
| Authentication logs                |  X      |  X    |     |  X    |  X  |  X    |  X       |  X         |  X  |  X   |         |
| AWS CloudTrail logs                |         |       |     |       |  X  |       |          |            |     |      |         |
| AWS OS logs                        |         |       |     |       |  X  |       |          |            |     |      |         |
| Azure activity logs                |         |       |     |       |     |  X    |  X       |  X         |     |      |         |
| Azure OS logs                      |         |       |     |       |     |  X    |          |            |     |      |         |
| Binary file metadata               |  X      |  X    |     |  X    |  X  |  X    |          |            |  X  |      |         |
| BIOS                               |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| Browser extensions                 |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| Component firmware                 |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| Data loss prevention               |  X      |  X    |     |  X    |  X  |  X    |          |  X         |  X  |  X   |         |
| Detonation chamber                 |  X      |  X    |     |  X    |  X  |       |          |  X         |  X  |  X   |         |
| Digital certificate logs           |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| Disk forensics                     |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| DLL monitoring                     |  X      |       |     |       |     |       |          |            |     |      |         |
| DNS records                        |  X      |  X    |     |  X    |  X  |  X    |          |            |  X  |      |         |
| Domain registration                |         |       |  X  |       |     |       |          |            |     |      |         |
| EFI                                |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| Email gateway                      |  X      |  X    |  X  |  X    |  X  |       |          |  X         |  X  |  X   |         |
| Environment variable               |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| File monitoring                    |  X      |  X    |     |  X    |  X  |  X    |          |            |  X  |      |  X      |
| GCP audit logs                     |         |       |     |       |     |       |          |            |  X  |      |         |
| Host network interface             |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| Kernel drivers                     |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| Loaded DLLs                        |  X      |       |     |       |     |       |          |            |     |      |         |
| Mail server                        |  X      |  X    |  X  |  X    |  X  |       |          |  X         |  X  |  X   |         |
| Malware reverse engineering        |  X      |  X    |     |  X    |  X  |  X    |  X       |  X         |  X  |  X   |         |
| MBR                                |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| Named Pipes                        |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| Netflow/Enclave netflow            |  X      |  X    |     |  X    |  X  |  X    |          |            |  X  |      |  X      |
| Network device command history     |         |       |     |       |     |       |          |            |     |      |  X      |
| Network device configuration       |         |       |     |       |     |       |          |            |     |      |  X      |
| Network device logs                |  X      |  X    |  X  |  X    |  X  |  X    |          |            |  X  |      |  X      |
| Network device run-time memory     |         |       |     |       |     |       |          |            |     |      |  X      |
| Network intrusion detection system |  X      |  X    |     |  X    |  X  |  X    |          |            |  X  |      |         |
| Network protocol analysis          |  X      |  X    |     |  X    |  X  |  X    |          |            |  X  |      |  X      |
| OAuth audit logs                   |         |       |     |       |     |       |          |            |     |  X   |         |
| Office 365 account logs            |         |       |     |       |     |       |          |  X         |     |      |         |
| Office 365 audit logs              |         |       |     |       |     |       |          |  X         |     |      |         |
| Office 365 trace logs              |         |       |     |       |     |       |          |  X         |     |      |         |
| Packet capture                     |  X      |  X    |  X  |  X    |  X  |  X    |          |            |  X  |      |  X      |
| PowerShell logs                    |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| Process command-line parameters    |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| Process monitoring                 |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| Process use of network             |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| Sensor health and status           |  X      |  X    |     |  X    |  X  |  X    |  X       |  X         |  X  |  X   |         |
| Services                           |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| Social media monitoring            |         |       |  X  |       |     |       |          |            |     |      |         |
| SSL/TLS certificates               |         |       |  X  |       |     |       |          |            |     |      |         |
| SSL/TLS inspection                 |  X      |  X    |     |  X    |  X  |  X    |          |            |  X  |      |         |
| Stackdriver logs                   |         |       |     |       |     |       |          |            |  X  |      |         |
| System calls                       |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| Third-party application logs       |  X      |  X    |     |  X    |  X  |  X    |          |            |  X  |  X   |         |
| User interface                     |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| VBR                                |  X      |  X    |     |  X    |     |       |          |            |     |      |         |
| Web application firewall logs      |  X      |  X    |     |  X    |  X  |  X    |          |            |  X  |  X   |         |
| Web logs                           |  X      |  X    |  X  |  X    |  X  |  X    |          |            |  X  |  X   |         |
| Web proxy                          |  X      |  X    |     |  X    |  X  |  X    |          |            |  X  |      |         |
| Windows Error Reporting            |  X      |       |     |       |     |       |          |            |     |      |         |
| Windows event logs                 |  X      |       |     |       |     |       |          |            |     |      |         |
| Windows Registry                   |  X      |       |     |       |     |       |          |            |     |      |         |
| WMI Objects                        |  X      |       |     |       |     |       |          |            |     |      |         |