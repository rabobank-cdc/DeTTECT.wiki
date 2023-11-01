It is essential for blue teams to have a good understanding of where they have detection, the level of detection and where they lack detection. Using the [YAML techniques administration file](YAML-administration-techniques_v1_2) you can administrate the level of detection you have on ATT&CK techniques.

### Getting started
You can find a short explanation on how to get started scoring your detections to determine your detection coverage [here](How-to-use-the-framework#score-detection-and-determine-your-detection-coverage).

### What information can be recorded
You can record the following in the [YAML techniques administration file](YAML-administration-techniques_v1_2):

- The type of system(s) the detection applies to (e.g. Windows endpoints, Windows servers, Linux servers, crown jewel x, etc.).
  - You can have multiple detections per technique in the YAML file to allow detailed scoring of your detections per type of system. This can be achieved using the [`applicable_to`](YAML-administration-techniques_v1_2#detection-object) property. See T1055 in the example file: [techniques-administration-endpoints.yaml](https://github.com/rabobank-cdc/DeTTECT/blob/master/sample-data/techniques-administration-endpoints.yaml).
  -  We recommend using the same `applicable_to` values between your technique and your data source administration file.
- Where the detection resides.
- A possible comment.
  - If you want to have a multiline comment in the Excel output. We recommend making use of `|`. For more info have a look at: https://yaml-multiline.info/.
- The date when the detection was implemented or improved.
- A detection score. More on this can be found [here](Detection-scoring).
  - You can keep track of changes in the score by having multiple [`score` objects](YAML-administration-techniques_v1_2#score-object) within a [`score_logbook`](YAML-administration-techniques_v1_2#detection-object). See for example ATT&CK technique T1569.002 in the sample [technique administration file](https://github.com/rabobank-cdc/DeTTECT/blob/master/sample-data/techniques-administration-endpoints.yaml).
- You can add anything else you want to record by adding your own key-value pairs.


### Visualise in the ATT&CK Navigator

To generate a layer file for the [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/#comment_underline=false&metadata_underline=false) based on the technique  administration file, you can run the following command:
```
python dettect.py d -ft sample-data/techniques-administration-endpoints.yaml -l
```

<img src="images/example_detection.png" alt="DeTT&CT - Detection coverage">


### Excel output

You can generate an Excel sheet containing all information within the YAML file on your detections:
```
python dettect.py d -ft sample-data/techniques-administration-endpoints.yaml --excel
```

 <img src="images/example_detection_excel.png" alt="DeTT&CT - Detections Excel output">
