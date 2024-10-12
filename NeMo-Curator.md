# Contents

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/NeMo-Curator#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/NeMo-Curator#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/NeMo-Curator#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/NeMo-Curator#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/NeMo-Curator#troubleshooting)

# Installation
Further installation instructions can be found on the [NeMo Curator repository](https://github.com/NVIDIA/NeMo-Curator/tree/main)

## Installing NeMo Curator on Docker Linux Image

### Requirements
* Python 3.10 

### Base image
* Python base image `python:3.10-slim` for a lightweight container and to meet NeMo Curator requirements
```
FROM python:3.10-slim
```

### Run the essential packages
* Prepares the Dockerfile by installing essential packages for NeMo Curator
     * `RUN apt-get update` updates the package index
     * `&&` ensures the previous command succeded
     * `apt-get install` install packages using advanced package tool
     * `-y` answer "yes" automatically
     * `\` allows the command to continue on the next line
     * `build-essential` collection of meta packages
     * `python3-dev` necessary header files and static libraries 
     * `rm -rf /var/lib/apt/lists/*` removes the cached package files
```
 RUN apt-get update && apt-get install -y \
    build-essential \
    python3-dev \
    && rm -rf /var/lib/apt/lists/*
```
### Run the Cython installer
* Run the installer
     * `-q` reduces output during installation
     * `-U` upgrades package to latest version 
```
RUN pip install -qU cython
```
### Run the NeMo Curator installer
* Run the installer
     * `-q` reduces output during installation
     * `-U` upgrades package to latest version 
```
RUN pip install -qU nemo-curator
```
# Configuration

# Implementation

# Usage

# Troubleshooting

### Maximum recursion depth exceeded error
1. Check for conflicts of the `pydantic` package with MistralAI
2. Try installing a earlier version of Pydantic via `requirements.txt` 
     * Add `pydantic==1.0` to `requirements.txt`
     * Build Docker image
3. If conflict still exists install newer version of Pydantic
     * i.e. Add `pydantic==2.5.2` to `requirements.txt`
