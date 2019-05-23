For blue teams it is crucial to know what data log sources you have, what the quality is and if it can be used to perform data analytics. Having that, you are able to know if you can find certain attacker behaviours (which make themselves visible in one or more log sources) or if you can build new detections.

One of the first steps in using DeTT&CT is making an inventory of your data sources. ATT&CK has defined around 50 different types of data sources, which we included in this framework.


### What information can be recorded
Using the [YAML data source administration file](YAML-administration-data-sources) you can administrate all of your data sources and record the following:

- The date when you registered the entry in DeTT&CT.
- The data when you connected the data source to your security data lake.
- In which product(s) the data resides.
- A flag to indicate if the data source can be used to perform (more advanced) data analytics.
- A possible comment.
  -  We recommend to make use of `|` to have multiline comments in the Excel output. For more info have a look at: https://yaml-multiline.info/ or T1171 in the example file: [techniques-administration-endpoints.yaml](https://github.com/rabobank-cdc/DeTTACT/blob/master/sample-data/techniques-administration-endpoints.yaml).
- Data quality. Explained [here](Data-quality).


### Visualise in the ATT&CK Navigator

Based on the data sources defined and scored in the data source administration file. DeTT&CT can generate an [ATT&CK Navigator](https://github.com/mitre-attack/attack-navigator) layer file. The data sources are mapped to the ATT&CK techniques to visualise  your visibility coverage. This gives you a rough overview on your potential visibility coverage. Often, this is the first step in getting an overview on your actual visibility coverage (see: [How to use the framework](Getting-started#how-to-use-the-framework)).

To generate a layer file for the ATT&CK Navigator based on the data sources administration file you can run the following command:
```
python dettact.py ds -f sample-data/data-sources-endpoints.yaml -l
```

<img src="images/example_data_sources.png" alt="DeTT&CT - Data sources">