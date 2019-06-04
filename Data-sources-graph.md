Your data sources are always in motion. The number of data sources are growing, new products appear, more sources are connected to your security data lake, etc. To keep track of this development, DeTT&CT can generate a graph with the number of added data sources plotted through time.

To generate a graph based on the data sources administration file, you can run the following command:
```
python dettact.py ds -f sample-data/data-sources-endpoints.yaml -g
```

<img src="images/example_data_sources_graph.png" alt="DeTT&CT - Data sources graph">