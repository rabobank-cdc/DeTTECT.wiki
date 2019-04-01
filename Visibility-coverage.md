It is very important for blue teams to have a good understanding on where they have visibility, the level of visibility and where they are lacking visibility. Using the [YAML techniques administration file](YAML-administration-techniques) you can administrate the level of visibility you have on ATT&CK techniques. The following can be recorded:
- A visibility score. More on this can be found [here](Visibility-scoring).
- A possible comment.

A starting point to score your visibility could be to create a YAML techniques administration file based on your data sources as explained in: [Getting started - How to use the framework: Map data sources](Getting-started#How-to-use-the-framework). Of course, other approaches are possible.

To generate a layer file for the [ATT&CK Navigator](https://github.com/mitre-attack/attack-navigator) based on the technique  administration file you can run the following command:
```
python blue_attack.py v -ft sample-data/techniques-administration-endpoints.yaml -fd sample-data/data-sources-endpoints.yaml -l
```

<img src="images/example_visibility.png" alt="Blue ATT&CK - Visibility coverage">