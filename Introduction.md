The [Cyber Threat Intelligence Repository](https://github.com/mitre/cti) of MITRE ATT&CK contains loads of valuable information on:
- TTPs (Tactics, Techniques and Procedures)
- Groups (threat actors)
- Software (software used by threat actors)
- Data sources (visibility required for detection and incident response)

The relationship between these types of information can be visualised using the following diagram:

<img src="images/attack_objects.png" alt="MITRE ATT&CK" width=75% height=75%>

\
You can map the information you have on the above in your own organisation on top of ATT&CK. Blue ATT&CK delivers a framework to do exactly that. To help you to administrate your blue team's data sources (including data quality), visibility and detection. And have a way to administrate the threat intelligence you get from your own intelligence team or feed. Which can then also be compared to your current detection or visibility coverage.

Blue ATT&CK administrates all this information within different YAML files and a [scoring table](https://github.com/rabobank-cdc/Blue-ATTACK/raw/master/scoring_table.xlsx) is provided to have a standardised way of scoring your data quality, visibility and detection. A Python tool is used (`blue_attack.py`) to generate all kind of output:
- ATT&CK Navigator layer files
- Excel files
- Graphs

For example, Blue ATT&CK can generate a layer file for the ATT&CK Navigator which shows you your visibility, detection coverage or techniques and software by used by certain threat actors.