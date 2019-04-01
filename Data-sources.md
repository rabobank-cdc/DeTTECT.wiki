For blue teams it is crucial to know what data you have in order to know if you can find certain attacker behaviours or how to build new detections. First step is to make an inventory on all of your data sources. MITRE ATT&CK has defined around 50 different types of data sources, which we included in this framework. Using the [YAML data source administration file](YAML-administration-data-sources) you can administrate all of your data sources and record the following:

- The date when you registered the entry in Blue ATT&CK.
- The data when you connected the data source to your security data lake.
- In which product(s) the data resides.
- A flag to indicate if the data source can be used to perform (more advanced) data analytics.
- A possible comment.
- Data quality. Explained [here](Data-quality).

Based on the data sources defined and scored in the data source administration file. Blue ATT&CK can generate an [ATT&CK Navigator](https://github.com/mitre-attack/attack-navigator) layer file. The data sources are mapped to the ATT&CK techniques to visualise  your visibility coverage. This gives you a rough overview on your visibility coverage. Often, this is the first step in getting an overview on your actual visibility coverage (see: [How to use the framework](Getting-started#how-to-use-the-framework)
)
To generate a layer file for the ATT&CK Navigator based on the data sources administration file you can run the following command:
```
python blue_attack.py ds -f sample-data/data-sources-endpoints.yaml -l
```

<img src="images/example_data_sources.png" alt="Blue ATT&CK - Data sources">