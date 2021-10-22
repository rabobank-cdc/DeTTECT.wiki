Below you will find all the help texts present in `dettect.py`:
- [Main](#main)
- [Editor](#editor)
- [Datasource](#datasource)
- [Visibility](#visibility)
- [Detection](#detection)
- [Group](#group)
- [Generic](#generic)

### Main
`python dettect.py -h`

```
usage: dettect.py [-h] [--version] [-i]  ...

Detect Tactics, Techniques & Combat Threats

optional arguments:
  -h, --help         show this help message and exit
  --version          show program's version number and exit
  -i, --interactive  launch the interactive menu, which has support for all
                     modes but not all of the arguments that are available in
                     the CLI

MODE:
  Select the mode to use. Every mode has its own arguments and help info
  displayed using: {editor, datasource, visibility, detection, group,
  generic} --help

  
    editor (e)       DeTT&CT Editor
    datasource (ds)  data source mapping and quality
    visibility (v)   visibility coverage mapping based on techniques and data
                     sources
    detection (d)    detection coverage mapping based on techniques
    group (g)        threat actor group mapping
    generic (ge)     includes: statistics on ATT&CK data source and updates on
                     techniques, groups and software

Source: https://github.com/rabobank-cdc/DeTTECT
```

### Editor
`python dettect.py editor -h`

```
usage: dettect.py editor [-h] [-p PORT]

Start the DeTT&CT Editor for easy editing the YAML administration files

optional arguments:
  -h, --help            show this help message and exit
  -p PORT, --port PORT  port where the webserver listens on (default is 8080)
```

### Datasource
`python dettect.py datasource -h`

```
usage: dettect.py datasource [-h] [-ft FILE_TECH] -fd FILE_DS
                             [-p {all,PRE,Windows,macOS,Linux,Office 365,Azure AD,Google Workspace,IaaS,SaaS,Network,Containers}]
                             [-s SEARCH] [-l] [-e] [-g] [-y] [-ya] [-u]
                             [-of OUTPUT_FILENAME] [-ln LAYER_NAME] [--health]
                             [--local-stix-path LOCAL_STIX_PATH]
                             [--update-to-sub-techniques]

Create a heat map based on data sources, output data sources to Excel or
generate a data source improvement graph.

optional arguments:
  -h, --help            show this help message and exit
  -ft FILE_TECH, --file-tech FILE_TECH
                        path to the technique administration YAML file (used
                        with the option '-u, --update' to update the
                        visibility scores)
  -fd FILE_DS, --file-ds FILE_DS
                        path to the data source administration YAML file
  -p {all,PRE,Windows,macOS,Linux,Office 365,Azure AD,Google Workspace,IaaS,SaaS,Network,Containers}, --platform {all,PRE,Windows,macOS,Linux,Office 365,Azure AD,Google Workspace,IaaS,SaaS,Network,Containers}
                        specify the platform for the Navigator layer file
                        (default = platform(s) specified in the YAML file).
                        Multiple platforms can be provided with extra
                        '-p/--platform' arguments
  -s SEARCH, --search SEARCH
                        only include data sources which match the provided EQL
                        query
  -l, --layer           generate a data source layer for the ATT&CK navigator
  -e, --excel           generate an Excel sheet with all data source
  -g, --graph           generate a graph with data sources added through time
  -y, --yaml            generate a technique administration YAML file with
                        visibility scores based on the number of available
                        data sources
  -ya, --yaml-all-techniques
                        include all ATT&CK techniques in the generated YAML
                        file (when the argument -y, --yaml is provided) that
                        apply to the platform(s) specified in the data source
                        YAML file
  -u, --update          update the visibility scores within a technique
                        administration YAML file based on changes within any
                        of the data sources. Past visibility scores are
                        preserved in the 'score_logbook', and manually
                        assigned scores are not updated without your approval.
                        The updated visibility scores are calculated in the
                        same way as with the option: -y, --yaml
  -of OUTPUT_FILENAME, --output-filename OUTPUT_FILENAME
                        set the output filename
  -ln LAYER_NAME, --layer-name LAYER_NAME
                        set the name of the Navigator layer
  --health              check the YAML file(s) for errors
  --local-stix-path LOCAL_STIX_PATH
                        path to a local STIX repository to use DeTT&CT offline
                        or to use a specific version of STIX objects
  --update-to-sub-techniques
                        Update the technique administration YAML file to
                        ATT&CK with sub-techniques
```

### Visibility
`python dettect.py visibility -h`

```
usage: dettect.py visibility [-h] -ft FILE_TECH [-fd FILE_DS]
                             [-p {all,PRE,Windows,macOS,Linux,Office 365,Azure AD,Google Workspace,IaaS,SaaS,Network,Containers}]
                             [-sd SEARCH_DETECTION] [-sv SEARCH_VISIBILITY]
                             [--all-scores] [-l] [-e] [-o] [-g]
                             [-of OUTPUT_FILENAME] [-ln LAYER_NAME] [--health]
                             [--local-stix-path LOCAL_STIX_PATH]
                             [--update-to-sub-techniques]

Create a heat map based on visibility scores, overlay visibility with
detections, output to Excel or check the health of the technique
administration YAML file.

optional arguments:
  -h, --help            show this help message and exit
  -ft FILE_TECH, --file-tech FILE_TECH
                        path to the technique administration YAML file (used
                        to score the level of visibility)
  -fd FILE_DS, --file-ds FILE_DS
                        path to the data source administration YAML file (used
                        to add metadata on the involved data sources)
  -p {all,PRE,Windows,macOS,Linux,Office 365,Azure AD,Google Workspace,IaaS,SaaS,Network,Containers}, --platform {all,PRE,Windows,macOS,Linux,Office 365,Azure AD,Google Workspace,IaaS,SaaS,Network,Containers}
                        specify the platform for the Navigator layer file
                        (default = platform(s) specified in the YAML file).
                        Multiple platforms can be provided with extra
                        '-p/--platform' arguments
  -sd SEARCH_DETECTION, --search-detection SEARCH_DETECTION
                        only include detection objects which match the
                        provided EQL query
  -sv SEARCH_VISIBILITY, --search-visibility SEARCH_VISIBILITY
                        only include visibility objects which match the
                        provided EQL query
  --all-scores          include all 'score' objects from the 'score_logbook'
                        in the EQL search. The default behaviour is to only
                        include the most recent 'score' objects
  -l, --layer           generate a visibility layer for the ATT&CK navigator
  -e, --excel           generate an Excel sheet with all administrated
                        techniques
  -o, --overlay         generate a visibility layer overlaid with detections
                        for the ATT&CK navigator
  -g, --graph           generate a graph with visibility added through time
  -of OUTPUT_FILENAME, --output-filename OUTPUT_FILENAME
                        set the output filename
  -ln LAYER_NAME, --layer-name LAYER_NAME
                        set the name of the Navigator layer
  --health              check the YAML file for errors
  --local-stix-path LOCAL_STIX_PATH
                        path to a local STIX repository to use DeTT&CT offline
                        or to use a specific version of STIX objects
  --update-to-sub-techniques
                        Update the technique administration YAML file to
                        ATT&CK with sub-techniques
```

### Detection
`python dettect.py detection -h`

```
usage: dettect.py detection [-h] -ft FILE_TECH [-fd FILE_DS]
                            [-p {all,PRE,Windows,macOS,Linux,Office 365,Azure AD,Google Workspace,IaaS,SaaS,Network,Containers}]
                            [-sd SEARCH_DETECTION] [-sv SEARCH_VISIBILITY]
                            [--all-scores] [-l] [-e] [-o] [-g]
                            [-of OUTPUT_FILENAME] [-ln LAYER_NAME] [--health]
                            [--local-stix-path LOCAL_STIX_PATH]
                            [--update-to-sub-techniques]

Create a heat map based on detection scores, overlay detections with
visibility, generate a detection improvement graph, output to Excel or check
the health of the technique administration YAML file.

optional arguments:
  -h, --help            show this help message and exit
  -ft FILE_TECH, --file-tech FILE_TECH
                        path to the technique administration YAML file (used
                        to score the level of detection)
  -fd FILE_DS, --file-ds FILE_DS
                        path to the data source administration YAML file (used
                        in the overlay with visibility to add metadata on the
                        involved data sources)
  -p {all,PRE,Windows,macOS,Linux,Office 365,Azure AD,Google Workspace,IaaS,SaaS,Network,Containers}, --platform {all,PRE,Windows,macOS,Linux,Office 365,Azure AD,Google Workspace,IaaS,SaaS,Network,Containers}
                        specify the platform for the Navigator layer file
                        (default = platform(s) specified in the YAML file).
                        Multiple platforms can be provided with extra
                        '-p/--platform' arguments
  -sd SEARCH_DETECTION, --search-detection SEARCH_DETECTION
                        only include detection objects which match the
                        provided EQL query
  -sv SEARCH_VISIBILITY, --search-visibility SEARCH_VISIBILITY
                        only include visibility objects which match the
                        provided EQL query
  --all-scores          include all 'score' objects from the 'score_logbook'
                        in the EQL search. The default behaviour is to only
                        include the most recent 'score' objects
  -l, --layer           generate detection layer for the ATT&CK navigator
  -e, --excel           generate an Excel sheet with all administrated
                        techniques
  -o, --overlay         generate a detection layer overlaid with visibility
                        for the ATT&CK navigator
  -g, --graph           generate a graph with detections added through time
  -of OUTPUT_FILENAME, --output-filename OUTPUT_FILENAME
                        set the output filename
  -ln LAYER_NAME, --layer-name LAYER_NAME
                        set the name of the Navigator layer
  --health              check the YAML file(s) for errors
  --local-stix-path LOCAL_STIX_PATH
                        path to a local STIX repository to use DeTT&CT offline
                        or to use a specific version of STIX objects
  --update-to-sub-techniques
                        Update the technique administration YAML file to
                        ATT&CK with sub-techniques
```

### Group
`python dettect.py group -h`

```
usage: dettect.py group [-h] [-g GROUPS] [-o OVERLAY]
                        [-t {group,visibility,detection}] [--software-group]
                        [-p {all,PRE,Windows,macOS,Linux,Office 365,Azure AD,Google Workspace,IaaS,SaaS,Network,Containers}]
                        [-sd SEARCH_DETECTION] [-sv SEARCH_VISIBILITY]
                        [--all-scores] [-of OUTPUT_FILENAME] [-ln LAYER_NAME]
                        [--health] [--local-stix-path LOCAL_STIX_PATH]
                        [--update-to-sub-techniques]

Create threat actor group heat maps, compare group(s) and compare group(s)
with visibility and detection coverage.

optional arguments:
  -h, --help            show this help message and exit
  -g GROUPS, --groups GROUPS
                        specify the ATT&CK Groups to include. Group can be its
                        ID, name or alias (default is all groups). Multiple
                        Groups can be provided with extra '-g/--group'
                        arguments. Another option is to provide a YAML file
                        with a custom group(s)
  -o OVERLAY, --overlay OVERLAY
                        specify what to overlay on the group(s) (provided
                        using the arguments \-g/--groups\): group(s),
                        visibility or detection. When overlaying a GROUP: the
                        group can be its ATT&CK ID, name or alias. Multiple
                        Groups can be provided with extra '-o/--overlay'
                        arguments. Another option is to provide a YAML file
                        with a custom group(s). When overlaying VISIBILITY or
                        DETECTION provide a YAML with the technique
                        administration.)
  -t {group,visibility,detection}, --overlay-type {group,visibility,detection}
                        specify the type of overlay (default = group)
  --software-group      add techniques to the heat map by checking which
                        software is used by group(s), and hence which
                        techniques the software supports (does not influence
                        the scores). If overlay group(s) are provided, only
                        software related to those group(s) are included
  -p {all,PRE,Windows,macOS,Linux,Office 365,Azure AD,Google Workspace,IaaS,SaaS,Network,Containers}, --platform {all,PRE,Windows,macOS,Linux,Office 365,Azure AD,Google Workspace,IaaS,SaaS,Network,Containers}
                        specify the platform (default = all). Multiple
                        platforms can be provided with extra '-p/--platform'
                        arguments
  -sd SEARCH_DETECTION, --search-detection SEARCH_DETECTION
                        only include detection objects which match the
                        provided EQL query
  -sv SEARCH_VISIBILITY, --search-visibility SEARCH_VISIBILITY
                        only include visibility objects which match the
                        provided EQL query
  --all-scores          include all 'score' objects from the 'score_logbook'
                        in the EQL search. The default behaviour is to only
                        include the most recent 'score' objects
  -of OUTPUT_FILENAME, --output-filename OUTPUT_FILENAME
                        set the output filename
  -ln LAYER_NAME, --layer-name LAYER_NAME
                        set the name of the Navigator layer
  --health              check the YAML file(s) for errors
  --local-stix-path LOCAL_STIX_PATH
                        path to a local STIX repository to use DeTT&CT offline
                        or to use a specific version of STIX objects
  --update-to-sub-techniques
                        Update the technique administration YAML file to
                        ATT&CK with sub-techniques
```

### Generic
`python dettect.py generic -h`

```
usage: dettect.py generic [-h] [-ds] [-m {enterprise,mobile}]
                          [-u {techniques,groups,software}]
                          [--sort {modified,created}]
                          [--local-stix-path LOCAL_STIX_PATH]

Generic functions which will output to stdout.

optional arguments:
  -h, --help            show this help message and exit
  -ds, --datasources    get a sorted count on how many ATT&CK Enterprise
                        techniques are covered by a particular Data Source
  -m {enterprise,mobile}, --mitigations {enterprise,mobile}
                        get a sorted count on how many ATT&CK Enterprise or
                        Mobile techniques are covered by a Mitigation
  -u {techniques,groups,software}, --updates {techniques,groups,software}
                        get a sorted list for when updates were released for
                        techniques, groups or software
  --sort {modified,created}
                        sorting of the output from '-u/--update' on modified
                        or creation date (default = modified)
  --local-stix-path LOCAL_STIX_PATH
                        path to a local STIX repository to use DeTT&CT offline
                        or to use a specific version of STIX objects
```
