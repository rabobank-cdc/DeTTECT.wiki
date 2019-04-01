It is very important for blue teams to have a good understanding on where they have detection, the level of detection and where they are lacking detection. Using the [YAML techniques administration file](YAML-administration-techniques) you can administrate the level of detection you have on ATT&CK techniques. The following can be recorded:


- The date when you registered the entry in Blue ATT&CK.
- The date when you implemented the detection.
- A detection score. More on this can be found [here](Detection-scoring).
- Where the detection resides.
- A possible comment.

To generate a layer file for the [ATT&CK Navigator](https://github.com/mitre-attack/attack-navigator) based on the technique  administration file you can run the following command:
```
python blue_attack.py d -ft sample-data/techniques-administration-endpoints.yaml -l
```

<img src="images/example_detection.png" alt="Blue ATT&CK - Detection coverage">