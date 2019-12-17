# Future developments
See below the list of possible future developments.

- ~~Data source quality and visibility:~~
  - [x]  ~~Add weights to the data quality dimensions to allow a better calculation of an overall data quality score.~~
  - [x]  ~~Ignore data sources with poor quality in the logic to derive the rough visibility on ATT&CK techniques.~~
     - ~~(*With the introduction of EQL queries, this can be influenced by the user in multiple ways.*)~~
  - [x]  ~~Allow for updating your visibility scores (within the technique administration YAML file) based on modifications made in your data source administration.~~
- Scoring changelog:
  - [x]  ~~Have a changelog for recording any notable changes in your scores for visibility, detection~~ and data source quality.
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
  - [x]  ~~Data sources: check for missing data sources in data sources administration files.~~
- Minimal visibility
  - [ ]  Integrate information into the framework on what a minimal set of visibility for a technique should be, before you can say to have useful visibility (e.g. technique X requires at least to have visibility on process monitoring, process command line monitoring and DLL monitoring).
- Protective controls
  - [ ]  Add the possibility to administrate and score preventive and protective controls.