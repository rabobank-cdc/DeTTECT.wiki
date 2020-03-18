[YAML](https://en.wikipedia.org/wiki/YAML) stands for "YAML Ain't Markup Language" and is a human-readable data serialisation language. Its footprint is smaller than XML and more readable compared to JSON.

DeTT&CT uses YAML files to administrate data sources, visibility,
techniques and groups. The following file types can be identified:

- Data sources administration:
  - [`sample-data/data-sources-endpoints.yaml`](https://github.com/rabobank-cdc/DeTTECT/blob/master/sample-data/data-sources-endpoints.yaml)
  - [`sample-data/data-sources-empty.yaml`](https://github.com/rabobank-cdc/DeTTECT/blob/master/sample-data/data-sources-empty.yaml)
- Technique administration (visibility and detection coverage)
  - [`sample-data/techniques-administration.yaml`](https://github.com/rabobank-cdc/DeTTECT/blob/master/sample-data/techniques-administration-endpoints.yaml)
- Groups administration
  - [`sample-data/groups.yaml`](https://github.com/rabobank-cdc/DeTTECT/blob/master/sample-data/groups.yaml)

## Editing YAML files

- To edit YAML files, use the [DeTT&CT Editor](https://rabobank-cdc.github.io/dettect-editor) or your favourite text editor.
  - The Editor is entirely client-side.
- The full YAML specification can be found
  [here](https://yaml.org/spec/1.2/spec.html).
- For a description of the data fields and objects, check the
  documentation pages:
  - [Data sources administration](YAML-administration-data-sources)
  - [Techniques administration](YAML-administration-techniques_v1_2)
  - [Groups administration](YAML-administration-groups)
