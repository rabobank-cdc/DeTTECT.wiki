In the current ATT&CK release of ICS, there are inconsistencies between the data on the [ICS wiki](https://collaborate.mitre.org/attackics/index.php/Main_Page) and the [STIX objects](https://github.com/mitre/cti/tree/master/ics-attack). Be aware that the ICS data from STIX is leading for DeTT&CT, and thus not the wiki because that cannot be accessed via an API.

## ATT&CK ICS
See below the inconsistencies we encountered while developing ATT&CK ICS support for DeTT&CT. We expect this to be resolved in the near future as MITRE is working on further [maturing ICS](https://medium.com/mitre-attack/attack-2022-roadmap-cd5a1a3387c7).

### Assets
*Note that in DeTT&CT we refer to assets as platforms (as is also done in the ICS STIX objects), like we also do for ATT&CK Enterprise.*

The [ICS wiki](https://collaborate.mitre.org/attackics/index.php/All_Assets) lists the following assets:
- [Control Server](https://collaborate.mitre.org/attackics/index.php/Control_Server)
- [Data Historian](https://collaborate.mitre.org/attackics/index.php/Data_Historian)
- [Engineering Workstation](https://collaborate.mitre.org/attackics/index.php/Engineering_Workstation)
- [Field Controller/RTU/PLC/IED](https://collaborate.mitre.org/attackics/index.php/Field_Controller/RTU/PLC/IED)
- [Human-Machine Interface](https://collaborate.mitre.org/attackics/index.php/Human-Machine_Interface)
- [Input/Output Server](https://collaborate.mitre.org/attackics/index.php/Input/Output_Server)
- [Safety Instrumented System/Protection Relay](https://collaborate.mitre.org/attackics/index.php/Safety_Instrumented_System/Protection_Relay)

However, in the STIX objects we can find three additional assets:
- Device Configuration/Parameters
- Windows
- None

### Group and Software IDs
The Group and Software IDs used on the ICS wiki can not necessarily be found within its corresponding STIX objects. This is most likely done for two /asons:
- Ensure consistency in the used IDs (from the perspective of STIX) when a Group or Software is present in both ICS and Enterprise.
- Prevent the use of overlapping IDs when a Group or Software is unique to ICS.

Examples:
- The Group ALLANITE, which only exists in ICS, has the ID G0009 on the wiki but G1000 within STIX. Most likely done to prevent overlap with Enterprise were G0009 already exists and refers to Deep Panda instead of ALLANITE.

  An example of Software would be ACAD/Medre.A (ICS wiki: S0018, ICS STIX: S1000).
- The Group APT33 has the ID G0003 on the ICS wiki, but in STIX it has ID G0064. This makes sense from an ATT&CK Enterprise perspective where we can also find APT33, but with ID G0064 instead of G0003.

  An example for Software would be Stuxnet (ICS wiki: S0010, ICS STIX: S0603, Enterprise STIX/wiki: S0603).
