You can use the recorded dates for [visibility objects](YAML-administration-techniques_v1_2) to generate a graph on the visibility objects added through time.

To generate a graph based on the techniques administration file, you can run the below command. Showing the improvement (also for detections)
within a [MITRE ATT&CK Navigator]((https://mitre-attack.github.io/attack-navigator/#comment_underline=false&metadata_underline=false)) layer is also possible. More info can be found [here](EQL#visualise-improvements-in-detection-coverage-over-time).
```
python dettect.py v -ft sample-data/techniques-administration-endpoints.yaml -g
```

<img src="images/example_visibility_graph.png" alt="DeTT&CT - Visibility graph">