<p><img src="https://raw.githubusercontent.com/endgameinc/eql/master/docs/_static/eql-whoami.jpg" alt="EQL" width=60% height=60%, align="left">

<blockquote>EQL is a language that can match events, generate sequences, stack data, build aggregations, and perform analysis. EQL is schemaless and supports multiple database backends. It supports field lookups, boolean logic, comparisons, wildcard matching, and function calls.</blockquote>

-- <cite> [EndGame](https://eql.readthedocs.io/en/latest/) </cite>

&nbsp;

Within DeTT&CT, EQL provides you powerful options to exclude or include particular objects (detections, visibility or data sources) from your techniques and data sources YAML administration files. More information on how to write EQL queries and its syntax can be found here: [EndGame's - Query Guide](https://eql.readthedocs.io/en/latest/query-guide/index.html)

**Content:**
- [Things to take into account](#things-to-take-into-account)
  - [Valid YAML objects](#valid-yaml-objects)
  - [Including historic scores / `--all-scores`](#including-historic-scores----all-scores)
  - [Custom YAML key-value pairs](#custom-yaml-key-value-pairs)
  - [Group YAML file](#group-yaml-file)
- [Tips](#tips)
  - [Print the schema](#print-the-schema)
- [Examples](#examples)
  - [Only include detections implemented at a specific location](#only-include-detections-implemented-at-a-specific-location)
  - [Exclude detections with a low score](#exclude-detections-with-a-low-score)
  - [Customise the rough visibility score](#customise-the-rough-visibility-score)
  - [Visualise improvements in detection coverage over time](#visualise-improvements-in-detection-coverage-over-time)
- [Schema](#schema)
  - [Data sources](#data-sources)
  - [Visibility](#visibility)
  - [Detection](#detection)

### Things to take into account
#### Valid YAML objects
When including/excluding certain YAML objects take into account that the result should match the [schema](#schema). If not, DeTT&CT throws an error. Function call like `| count` will therefore not work. However, it does execute and shows you the result of the query.

#### Including historic scores / `--all-scores`
When you want to visualise how detection/visibility scores looked like in a certain period (e.g. to show how you have improved) using visuals created in the ATT&CK navigator. Be sure to use the option `--all-scores`. Otherwise only the most recent scores will be included in the EQL query. So, looking back in time use the options `--all-scores`.

#### Custom YAML key-value pairs
Searching on YAML key-value pairs you have added yourself to a techniques administration file, is not supported. It is supported for data source YAML administration files.

#### Group YAML file
We have no support, yet, for performing EQL queries on Group YAML files.


### Tips
#### Print the schema
When writing a query, and you are not sure how to build your query. It can help to create an invalid query on purpose. As this will print out the schema. For example, see below the schema for the detection object:

```
python dettect.py d -ft sample-data/techniques-administration-endpoints.yaml --search-detection "schema"
Error at line:1,column:1
Field not recognised
schema
^^^^^^

Take into account the following schema:
{'techniques': {'detection': {'applicable_to': ['string'],
                              'comment': 'string',
                              'location': ['string'],
                              'score_logbook': {'comment': 'string',
                                                'date': 'mixed',
                                                'score': 'number'}},
                'event_type': 'string',
                'technique_id': 'string',
                'technique_name': 'string'}}
```

### Examples
Below you will find a few examples on how to get started using EQL in DeTT&CT.

#### Filter on `applicable_to`
If you want to filter on the key-value pair `applicable_to` within the techniques administration YAML file, you can no longer use the option `'-a, --applicable'`. You can get the same result using an EQL query. For example, to only include 'client endpoints':
```
python dettect.py d -ft sample-data/techniques-administration-endpoints.yaml  --layer --search-detection "techniques where arrayContains(detection.applicable_to, 'client endpoints')"
```
Multiple `applicable_to` values can be provided by adding a comma after `'client endpoints'` and a new value.

#### Only include detections implemented at a specific location
The EQL query for including only detections implemented at a specific location can be achieved with a very similar query as used within filtering on `applicable_to`. Again we use the EQL function `arrayContains`:
```
--search-detection "techniques where arrayContains(detection.location, 'EDR')"
```

#### Exclude detections with a low score
You may have a use case in which you want to filter out detection with a low score such as 1 and focus on the higher scores:
```
--search-detection "techniques where detection.score_logbook.score > 1"
```

#### Customise the rough visibility score
When generating a rough visibility score based on the number of data sources you have available you can choose, in multiple ways, to modify which data sources are included in the calculations.

For example:
 - Only include data sources which can be used in data analytics:
```
python dettect.py ds -fd sample-data/data-sources-endpoints.yaml -l --search "data_sources where available_for_data_analytics = true"
```
 - Only include data source for which the data quality dimension device completeness, data field completeness and retention have a score higher or equal to 3:
```
ds -fd sample-data/data-sources-endpoints.yaml -l --search "data_sources where data_quality.device_completeness >= 3 and data_quality.data_field_completeness >= 3 and data_quality.retention >= 3"
```

#### Visualise improvements in detection coverage over time
Once you have build-up history on when detection/visibility scores have changed (within the `score_logbook`), you can visualise this change within an ATT&CK Navigator layer file using an EQL query. Of course also without much history, this can be done purely based on when you have added new detections or visibility. We will describe an explain of detection coverage.

First, we create a layer showing only the detections with a date before 2017-11-01. Be aware that in these cases you have to include the option `--all-scores`. Otherwise, the EQL query will only include the most recent detection [`score` objects](YAML-administration-techniques_v1_2#score-object) (from within a `score_logbook`) and thereby creating a false representation of your detection coverage. For the sample technique administration file, this would not make a difference. However, imagine that the detection for T1041 was improved after 2017-11-01 to a score level of 4. In this case, the whole detection for T1041 is not part of the Navigator layer file, as only the most recent `score` objects were included in the search.

Detection coverage before 2017-11-01:
```
python dettect.py d -ft sample-data/techniques-administration-endpoints.yaml -l --search-detection "techniques where detection.score_logbook.date < '2017-11-01'" --all-scores
```

<p><img src="images/detection_coverage_before_20171101.png" alt="Detection coverage before 2017-11-01" width=100% height=100%, align="left">

&nbsp;<br><br>
And then we create a Navigator layer showing the current detection coverage:

```
python dettect.py d -ft sample-data/techniques-administration-endpoints.yaml -l
```

<p><img src="images/current_detection_coverage.png" alt="Current detection coverage" width=100% height=100%, align="left">

&nbsp;

### Schema
#### Data sources

```python
{'data_sources': {'data_source_name': 'string',
                  'date_registered': 'mixed',
                  'date_connected': 'mixed',
                  'products': ['string'],
                  'available_for_data_analytics': 'boolean',
                  'comment': 'string',
                  'data_quality': {'device_completeness': 'number',
                                   'data_field_completeness': 'number',
                                   'timeliness': 'number',
                                   'consistency': 'number',
                                   'retention': 'number'}}}
```

#### Visibility

```python
{'techniques': {'technique_id': 'string',
                'technique_name': 'string',
                'visibility': {'applicable_to': ['string'],
                               'location': ['string'],
                               'comment': 'string',
                               'score_logbook': {'date': 'mixed',
                                                 'score': 'number',
                                                 'comment': 'string'}}}}
```


#### Detection

```python
{'techniques': {'technique_id': 'string',
                'technique_name': 'string',
                'detection': {'applicable_to': ['string'],
                              'comment': 'string',
                              'score_logbook': {'date': 'mixed',
                                                'score': 'number',
                                                'comment': 'string'}}}}
```

