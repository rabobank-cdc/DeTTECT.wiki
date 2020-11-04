In this YAML file you can administrate information you have on threat actor groups.

Sample file: [groups.yaml](https://github.com/rabobank-cdc/DeTTECT/blob/master/sample-data/groups.yaml)

Current version: version 1.0

## File content

| Name      | Type                      | Required | Description                                                                                                                                                                                                                |
| :-------- | :------------------------ | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| version   | string                    | yes      | Version of this group administration file. The current version is 1.0.                                                                                                                                                     |
| file_type | string                    | yes      | Used to indicate what type of YAML file it is. Possible values: data-source-administration, technique-administration and group-administration. For data source administration the value should be: `group-administration`. |
| platform  | string or list of strings | yes      | Indicates the type of platform you are describing the techniques for. Possible values (in the list) are the MITRE ATT&CK platform values or 'all' to select all platforms: Windows, Linux, PRE, macOS, AWS, GCP, Azure, Azure AD, Office 365, SaaS, Network.          |
| groups    | list with group objects   | yes      | Contains all the information on threat actor groups. See the description of the [group object](#Group-object).                                                                                                             |
| notes     | string                    | no       | An optional field to include notes on this groups administration file.                                                                                                                                                     |

## Group object

| Name         | Type                                                    | Required | Description                                                                                                                                                                                                                                                                                             |
| :----------- | :------------------------------------------------------ | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| group_name   | string                                                  | yes      | The name of the threat actor.                                                                                                                                                                                                                                                                           |
| campaign     | string                                                  | no       | The name of a possible specific threat actor campaign.                                                                                                                                                                                                                                                  |
| technique_id | list of techniques IDs (optionally followed by a count) | yes      | Techniques used by this threat actor (within this campaign). <br><br>It is also possible to add a count to a technique. For an example see the first group object in the file: [20190319-RedCanary.yaml](https://github.com/rabobank-cdc/DeTTECT/blob/master/threat-actor-data/20190319-RedCanary.yaml) |
| software_id  | list of software IDs                                    | no       | Software used by this threat actor (within this campaign).                                                                                                                                                                                                                                              |
| enabled      | boolean (True or False)                                 | true     | Enable or disable the group. Having it disabled will cause it from not being loaded by the DeTT&CT Python tool.                                                                                                                                                                                         |
