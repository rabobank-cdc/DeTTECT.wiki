It is very important for blue teams to have a good understanding on where they have visibility, the level of visibility and where they are lacking visibility. Using the [YAML techniques administration file](YAML-administration-techniques_v1_1) you can administrate the level of visibility you have on ATT&CK techniques.

Use DeTT&CT in the way it works best for you. Scoring every single technique for visibility within the ATT&CK Matrix can be a lot of work. You therefore may only score what you know at that time and what you want to communicate to others or want to verify/compare.

A starting point to score your visibility could be to create a YAML techniques administration file based on your data sources as explained in: [How to use the framework: Score visibility](Getting-started#Score-visibility). Of course, other approaches are possible.

### What information can be recorded
The following can be recorded in the [YAML techniques administration file](YAML-administration-techniques_v1_1):
- The type of system(s) the visibility applies to (e.g. crown jewel X, endpoints, etc).
  - You can have multiple visibility objects per technique in the YAML file to allow detailed scoring of your visibility. See T1171 in the example file: [techniques-administration-endpoints.yaml](https://github.com/rabobank-cdc/DeTTACT/blob/master/sample-data/techniques-administration-endpoints.yaml).
- A visibility score. More on this can be found [here](Visibility-scoring).
- A possible comment.
  - If you want to have a multiline comment in the Excel output. We recommend to make use of `|`. For more info have a look at: https://yaml-multiline.info/ or T1171 in the example file: [techniques-administration-endpoints.yaml](https://github.com/rabobank-cdc/DeTTACT/blob/master/sample-data/techniques-administration-endpoints.yaml).


### Visualise in the ATT&CK Navigator

To generate a layer file for the [ATT&CK Navigator](https://github.com/mitre-attack/attack-navigator) based on the technique  administration file you can run the following command:
```
python dettact.py v -ft sample-data/techniques-administration-endpoints.yaml -fd sample-data/data-sources-endpoints.yaml -l
```

<img src="images/example_visibility.png" alt="DeTT&CT - Visibility coverage">


### Excel output

You can generate an Excel sheet containing all information within the YAML file on your visibility:
```
python dettact.py v -ft sample-data/techniques-administration-endpoints.yaml --excel
```

 <img src="images/example_visibility_excel.png" alt="DeTT&CT - Visibility Excel output">