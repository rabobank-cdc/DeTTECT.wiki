It is very important for blue teams to have a good understanding on where they have detection, the level of detection and where they are lacking detection. Using the [YAML techniques administration file](YAML-administration-techniques_v1_1) you can administrate the level of detection you have on ATT&CK techniques.

### What information can be recorded
The following can be recorded in the [YAML techniques administration file](YAML-administration-techniques_v1_1):

- The type of system(s) the detection applies to (e.g. crown jewel X, endpoints, etc).
  - You can have multiple detections per technique in the YAML file to allow detailed scoring of your detections. See T1171 in the example file: [techniques-administration-endpoints.yaml](https://github.com/rabobank-cdc/DeTTACT/blob/master/sample-data/techniques-administration-endpoints.yaml).
- The date when you registered the entry in DeTT&CT.
- The date when you implemented the detection.
- A detection score. More on this can be found [here](Detection-scoring).
- Where the detection resides.
- A possible comment.
  - If you want to have a multiline comment in the Excel output. We recommend to make use of `|`. For more info have a look at: https://yaml-multiline.info/ or T1171 in the example file: [techniques-administration-endpoints.yaml](https://github.com/rabobank-cdc/DeTTACT/blob/master/sample-data/techniques-administration-endpoints.yaml).


### Visualise in the ATT&CK Navigator

To generate a layer file for the [ATT&CK Navigator](https://github.com/mitre-attack/attack-navigator) based on the technique  administration file you can run the following command:
```
python dettact.py d -ft sample-data/techniques-administration-endpoints.yaml -l
```

<img src="images/example_detection.png" alt="DeTT&CT - Detection coverage">


### Excel output

You can generate an Excel sheet containing all information within the YAML file on your detections:
```
python dettact.py d -ft sample-data/techniques-administration-endpoints.yaml --excel
```

 <img src="images/example_detection_excel.png" alt="DeTT&CT - Detections Excel output">