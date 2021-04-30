For blue teams it is crucial to know what data (log) sources you have, what the quality is, and if it can be used in data analytics. Having that, you know if you can find certain attacker behaviours (which make themselves visible in one or more data sources) or if you can build new detections.

One of the first steps in using DeTT&CT is making an inventory of your data sources by scoring (as explained [here](data-quality-scoring) and [here](Getting-started#add-data-sources-and-score-data-quality)) the data quality (described [here](data-quality)). ATT&CK has over 30 different data sources, which are further divided into over 90 data components. All of the data components are included in this framework.


### What information can be recorded
Using the [YAML data source administration file](YAML-administration-data-sources) you can administrate all of your data sources and record the following:

- The date when you registered the entry in DeTT&CT.
- The data when you connected the data source to your security data lake.
- In which product(s) the data resides.
- A flag to indicate if the data source can be used in data analytics.
- A possible comment.
  -  We recommend making use of `|` to have multiline comments in the Excel output. For more info have a look at: https://yaml-multiline.info/ or T1557.001 in the example file: [techniques-administration-endpoints.yaml](https://github.com/rabobank-cdc/DeTTECT/blob/master/sample-data/techniques-administration-endpoints.yaml).
- Data quality. Explained [here](Data-quality).

An example data source administration YAML file can be found [here](https://github.com/rabobank-cdc/DeTTECT/blob/master/sample-data/data-sources-endpoints.yaml), and an empty data source administration file can be found [here](https://github.com/rabobank-cdc/DeTTECT/blob/master/sample-data/data-sources-empty.yaml). Both can be used as a template to get started. Also, take into account which data sources are applicable per platform as described on this [page](Data-sources-per-platform).


### Visualise in the ATT&CK Navigator

Based on the data sources defined and scored in the data source administration file. DeTT&CT can generate an [ATT&CK Navigator](https://github.com/mitre-attack/attack-navigator) layer file. The data sources are mapped to the ATT&CK techniques to visualise your rough visibility coverage. This gives you a rough overview of your potential visibility coverage. Often, this is the first step in getting an overview of your actual visibility coverage (see: [How to use the framework](Getting-started#how-to-use-the-framework)).

To generate a layer file for the ATT&CK Navigator based on the data sources administration file, you can run the following command:
```
python dettect.py ds -fd sample-data/data-sources-endpoints.yaml -l
```

<img src="images/example_data_sources.png" alt="DeTT&CT - Data sources">


### Excel output

You can generate an Excel sheet containing all your data sources, attributes, notes and data quality scores:
```
python dettect.py ds -fd sample-data/data-sources-endpoints.yaml -e
```

 <img src="images/data_sources_quality.png" alt="DeTT&CT - Data quality">