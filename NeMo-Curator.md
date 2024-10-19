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
![image](https://github.com/user-attachments/assets/fc72d640-121c-4ef5-a38b-0ef2ac649328)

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
![image](https://github.com/user-attachments/assets/61add1ba-f7d9-4b16-bc63-6c387ce1e80c)

### Run the Cython installer
* Run the installer
     * `-q` reduces output during installation
     * `-U` upgrades package to latest version 
```
RUN pip install -qU cython
```
![image](https://github.com/user-attachments/assets/16f35464-e924-4e68-b6e2-2a6c94da3144)

### Run the NeMo Curator installer
* Run the installer
     * `-q` reduces output during installation
     * `-U` upgrades package to latest version 
```
RUN pip install -qU nemo-curator
```
![image](https://github.com/user-attachments/assets/20901798-975a-457f-a4fe-35233c4a007c)

# Configuration
## NeMo Curator Dockerfile configuration
* Set environment variables, `ENV` 
```
ENV CURATOR_CONFIG=/app/curator.config.yaml
```
![image](https://github.com/user-attachments/assets/6d680141-bf6b-4fd7-8381-994df495e70a)

* Set up configuration file
```
preprocess:
  steps:
    - "custom_cleaner"
  custom_cleaner:
    path: "/path/to/custom_cleaner.py"
```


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
