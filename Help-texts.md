Below you will find all the help texts present in `dettect.py`:
- [Main](#Main)
- [Datasource](#Datasource)
- [Visibility](#Visibility)
- [Detection](#Detection)
- [Group](#Group)
- [Generic](#Generic)

### Main
`python dettect.py -h`

```
usage: dettect.py [-h] [--version] [-i]  ...

Detect Tactics, Techniques & Combat Threats

optional arguments:
  -h, --help         show this help message and exit
  --version          show program's version number and exit
  -i, --interactive  launch the interactive menu, which has support for all
                     modes

MODE:
  Select the mode to use. Every mode has its own arguments and help info
  displayed using: {visibility, detection, group, generic} --help


    datasource (ds)  data source mapping and quality
    visibility (v)   visibility coverage mapping based on techniques and data
                     sources
    detection (d)    detection coverage mapping based on techniques
    group (g)        threat actor group mapping
    generic (ge)     includes: statistics on ATT&CK data source and updates on
                     techniques, groups and software

Source: https://github.com/rabobank-cdc/DeTTECT
```

### Datasource
`python dettect.py datasource -h`

```
usage: dettect.py datasource [-h] -f FILE [-l] [-e] [-g] [-y]

Create a heat map based on data sources, output data sources to Excel or
generate a data source improvement graph.

optional arguments:
  -h, --help            show this help message and exit
  -f FILE, --file FILE  path to the data source administration YAML file
  -l, --layer           generate a data source layer for the ATT&CK navigator
  -e, --excel           generate an Excel sheet with all data source
  -g, --graph           generate a graph with data sources added through time
  -y, --yaml            generate a technique administration YAML file with
                        visibility scores based on the number of available
                        data sources
```

### Visibility
`python dettect.py visibility -h`

```
usage: dettect.py visibility [-h] -ft FILE_TECH [-fd FILE_DS] [-a APPLICABLE]
                             [-l] [-e] [-o] [--health]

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
  -a APPLICABLE, --applicable APPLICABLE
                        filter techniques based on the 'applicable_to' field
                        in the technique administration YAML file. Not
                        supported for Excel output
  -l, --layer           generate a visibility layer for the ATT&CK navigator
  -e, --excel           generate an Excel sheet with all administrated
                        techniques
  -o, --overlay         generate a visibility layer overlaid with detections
                        for the ATT&CK navigator
  --health              check the technique YAML file for errors
```

### Detection
`python dettect.py detection -h`

```
usage: dettect.py detection [-h] -ft FILE_TECH [-fd FILE_DS] [-a APPLICABLE]
                            [-l] [-e] [-o] [-g] [--health]

Create a heat map based on detection scores, overlay detections with
visibility, generate a detection improvement graph, output to Excel or check
the health of the technique administration YAML file.

optional arguments:
  -h, --help            show this help message and exit
  -ft FILE_TECH, --file-tech FILE_TECH
                        path to the technique administration YAML file (used
                        to score the level of visibility)
  -fd FILE_DS, --file-ds FILE_DS
                        path to the data source administration YAML file (used
                        in the overlay with visibility to add metadata on the
                        involved data sources)
  -a APPLICABLE, --applicable APPLICABLE
                        filter techniques based on the 'applicable_to' field
                        in the technique administration YAML file. Not
                        supported for Excel output
  -l, --layer           generate detection layer for the ATT&CK navigator
  -e, --excel           generate an Excel sheet with all administrated
                        techniques
  -o, --overlay         generate a detection layer overlaid with visibility
                        for the ATT&CK navigator
  -g, --graph           generate a graph with detections added through time
  --health              check the technique YAML file for errors
```

### Group
`python dettect.py group -h`

```
usage: dettect.py group [-h] [-g GROUPS] [-o OVERLAY]
                        [-t {group,visibility,detection}] [-a APPLICABLE]
                        [--software-group] [-p {all,Linux,macOS,Windows}]
                        [-s {attack,pre-attack}]

Create threat actor group heat maps, compare group(s) and compare group(s)
with visibility and detection coverage.

optional arguments:
  -h, --help            show this help message and exit
  -g GROUPS, --groups GROUPS
                        specify the groups to include separated using commas.
                        Group can be their ID, name or alias (default is all
                        groups). Other option is to provide a YAML file with a
                        custom group(s) (default = all)
  -o OVERLAY, --overlay OVERLAY
                        specify what to overlay on the group(s) (provided
                        using the arguments '-g/--groups'): group(s),
                        visibility or detection. When overlaying a GROUP: the
                        group can be their ID, name or alias separated using
                        commas. Or provide a file path of a YAML file with a
                        custom group(s). When overlaying DETECTION or
                        VISIBILITY provide a YAML with the technique
                        administration.
  -t {group,visibility,detection}, --overlay-type {group,visibility,detection}
                        specify the type of overlay (default = group)
  -a APPLICABLE, --applicable APPLICABLE
                        filter techniques in the detection or visibility
                        overlay based on the 'applicable_to' field in the
                        technique administration YAML file.
  --software-group      add techniques to the heat map by checking which
                        software is used by group(s), and hence which
                        techniques the software supports (does not influence
                        the scores). If overlay group(s) are provided, only
                        software related to those group(s) are included
  -p {all,Linux,macOS,Windows}, --platform {all,Linux,macOS,Windows}
                        specify the platform (default = Windows)
  -s {attack,pre-attack}, --stage {attack,pre-attack}
                        specify the stage (default = attack)

```

### Generic
`python dettect.py generic -h`

```
usage: dettect.py generic [-h] [-s] [-u {techniques,groups,software}]
                          [--sort {modified,created}]

Generic functions which will output to stdout.

optional arguments:
  -h, --help            show this help message and exit
  -s, --statistics      get a sorted count on how much techniques are covered
                        by a particular data source
  -u {techniques,groups,software}, --updates {techniques,groups,software}
                        get a sorted list for when updates were released for
                        techniques, groups or software
  --sort {modified,created}
                        sorting of the output from '-u/--update' on modified
                        or creation date (default = modified)
```
