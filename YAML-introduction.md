[YAML](https://en.wikipedia.org/wiki/YAML) stands for "YAML Ain't Markup
Language" and it is a human readable data serialisation language. Its
footprint is smaller than XML and it is more readable compared to JSON.

Blue ATT&CK uses YAML files to administrate data sources, visibility,
techniques and groups. The following file types can be identified:

- Data sources administration -
  `sample-data/data-sources-endpoints.yaml`
- Technique administration (visibility and detection coverage) -
  `sample-data/techniques-administration.yaml`
- Groups administration - `sample-data/groups.yaml`

## Editing YAML files

- To edit YAML files, just open up your favourite text editor.
- The full YAML specification can be found
  [here](https://yaml.org/spec/1.2/spec.html).
- For a description of the data fields and objects, check the
  documentation pages:
  - [Data sources administration](YAML-administration-data-sources)
  - [Techniques administration](YAML-administration-techniques)
  - [Groups administration](YAML-administration-groups)
