# Future developments
See below the list of possible future developments.

- Data source quality and visibility:
  - [ ]  Add weights to the data quality dimensions to allow a better calculation of an overall data quality score.
  - [ ]  Ignore data sources with a poor quality in the logic to derive the rough visibility on ATT&CK techniques.
  - [ ]  Allow for updating your visibility scores (within the technique administration YAML file) based on modifications made in your data source administration.
- Changelog:
  - [ ]  Have some kind of a changelog for recording any notable changes in your scores for data source quality, visibility and detection.
  - [ ]  Have those changes for (possible) improvements be reflected in the graphs for detections and data sources.
- ~~Groups:~~
  - [x]   ~~Have a group YAML file type that contains a count on how popular a certain technique is. This can be very useful to map things such as Red Canary's [Threat Detection Report 2019 (1st edition)](https://redcanary.com/resources/guides/threat-detection-report/).~~
- ~~Excel output for:~~
  - [x]  ~~Techniques administration YAML file: detection coverage.~~
- ~~Data quality Excel sheet:~~
  - [x]  ~~Add colours to the data quality scores in the Excel sheet.~~
- ~~YAML files:~~
  - [x]  ~~Create an option within the tool to migrate an old administration YAML file version to a new version (such as adding specific key-value pairs).~~
- MITRE ATT&CK updates
  - [ ]  Have a smart way of knowing what to update in your data source and technique administration files once MITRE publishes updates.
  - [ ]  Data sources: check for missing data sources in data sources administration files.
- Minimal visibility
  - [ ]  Integrate information into the framework on what a minimal set of visibility for a technique should be, before you can say to have useful visibility (e.g. technique X requires at least to have visibility on process monitoring, process command line monitoring and DLL monitoring).
- Protective controls
  - [ ]  Add the possibility to administrate and score protective controls.
