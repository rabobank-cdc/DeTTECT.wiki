The recorded dates on when new [detections are implemented](YAML-administration-techniques) can be used to generate a graph on the number of detections added through time.

To generate a graph based on the techniques administration file you can
run the following command:
```
python blue_attack.py d -ft sample-data/techniques-administration-endpoints.yaml -g
```

<img src="images/example_detection_graph.png" alt="Blue ATT&CK - Data sources graph">