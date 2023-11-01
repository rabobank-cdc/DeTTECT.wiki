The recorded dates on when new [detections are implemented](YAML-administration-techniques_v1_2) can be used to generate a graph on the number of detections added through time.

To generate a graph based on the techniques administration file, you can run the below command. Showing the improvement (also for visibility) within a [MITRE ATT&CK Navigator]((https://mitre-attack.github.io/attack-navigator/#comment_underline=false&metadata_underline=false)) layer is also possible. More info can be found [here](EQL#visualise-improvements-in-detection-coverage-over-time).
```
python dettect.py d -ft sample-data/techniques-administration-endpoints.yaml -g
```

<img src="images/example_detection_graph.png" alt="DeTT&CT - Data sources graph">