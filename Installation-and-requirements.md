The DeTT&CT framework consists of a Python tool, YAML administration files, the [DeTT&CT Editor](https://rabobank-cdc.github.io/dettect-editor) and [scoring tables](https://github.com/rabobank-cdc/DeTTECT/raw/master/scoring_table.xlsx) for the different aspects.

We provide a [Docker](#docker) image and Dockerfile for DeTT&CT, or it can be installed [locally](#local-installation).

## Docker
First, make sure to have [Docker](https://www.docker.com/get-started) available on your system.

You can choose to get the DeTT&CT docker image from Docker Hub or build it yourself.

**Content**
<!-- no toc -->
- [Get the image](#image)
  - [Get your image from Docker Hub](#get-your-image-from-docker-hub)
  - [Building the image yourself](#building-the-image-yourself)
- [Run the DeTT&CT image and interact with your container](#run-the-dettct-image-and-interact-with-your-container)
  - [Run/start the image](#runstart-the-image)
- [Upgrade to a new Docker image](#upgrade-to-a-new-docker-image)

### Image
#### Get your image from Docker Hub
- Download the image: `docker pull rabobankcdc/dettect:latest`

*We [automatically build](https://github.com/rabobank-cdc/DeTTECT/actions/workflows/build_Docker_image.yml) a fresh Docker image every week and push it to Docker Hub. This is done to minimise the change of having a Docker image with OS, software library or Python interpreter vulnerabilities.*

#### Building the image yourself
1. Clone the GitHub repository: `git clone https://github.com/rabobank-cdc/DeTTECT`
2. Go into the DeTT&CT directory: `cd DeTTECT`
3. Build the Docker image: `docker build -t dettect .` (this can take a while)

### Run the DeTT&CT image and interact with your container
The below two directories are essential when using DeTT&CT with Docker. These are shared between your Docker container and the host system to allow easy exchange of files:
- input \
Within this directory, you can put your data source, technique and group YAML administration files.
- output \
Within this directory, the output files from DeTT&CT are written. Such as ATT&CK Navigator layer files.

#### Run/start the image

When running the image take into account the following:
  - The `-v` flag should create the "input" and "output" directories on the host if they do not yet exist. If not, you have to create them manually.
  - Make sure to remove the namespace `rabobankcdc` from the command line arguments when you have built the image yourself.
  - Make sure that you allow sharing of drives between Docker and your host system ([Windows](https://docs.docker.com/docker-for-windows/#shared-drives), [Mac](https://docs.docker.com/docker-for-mac/#file-sharing)).
  - The TCP port 8080 within the container is mapped to port 8080 on the host, to allow you to access the DeTT&CT Editor locally (`-p hostPort:containerPort`). Choose another host port, if port 8080 is already in use. If you do not plan to run the Editor locally, you can  omit the following command line argument `-p 8080:8080`.
---
Execute the appropriate command to create the container and mount the input and output directories:

  - Linux and MacOS: `docker run -p 8080:8080 -v $(pwd)/output:/opt/DeTTECT/output -v $(pwd)/input:/opt/DeTTECT/input --name dettect -it rabobankcdc/dettect:latest /bin/bash`
  - Windows (cmd.exe): `docker run -p 8080:8080 -v %cd%/output:/opt/DeTTECT/output -v %cd%/input:/opt/DeTTECT/input --name dettect -it rabobankcdc/dettect:latest /bin/bash`
  - PowerShell: `docker run -p 8080:8080 -v ${PWD}/output:/opt/DeTTECT/output -v ${PWD}/input:/opt/DeTTECT/input --name dettect -it rabobankcdc/dettect:latest /bin/bash`

Start the container when it is no longer running (this should bring you straight back into the container with an interactive Bash shell)
 - `docker start -i dettect`

### Upgrade to a new Docker image
Execute the following steps to upgrade to a new version of DeTT&CT. Please note that the removal of the old container and corresponding image will **not** result in the removal of the input and output directory on your host. So, you can keep using the same input and output directory after the upgrade.

1. Stop the old container when it is running: `docker stop dettect`
2. Remove the old container: `docker rm dettect`
3. Remove the old image. If you have built the image locally, remove "rabobankcdc/" from the image name: `docker image rm rabobankcdc/dettect`
4. [Pull](#get-your-image-from-docker-hub) or [Build](#building-the-image-yourself) the new Docker image.

5. [Run](#runstart-the-image) the new Docker image.

## Local installation
#### Requirements

- Python 3.6 and higher
- Have the following Python packages installed with its appropriate version: `attackcti`, `eql`, `pandas`, `plotly`, `ruamel.yaml`, `simplejson`, `taxii2-client` and `xlsxwriter`. See below on how to perform the installation using the `requirements.txt` file.

#### Installation

1. `git clone https://github.com/rabobank-cdc/DeTTECT`
2. `pip install -r requirements.txt`