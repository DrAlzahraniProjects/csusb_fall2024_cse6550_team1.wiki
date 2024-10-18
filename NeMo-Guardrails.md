# Contents

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/NeMo-Guardrails#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/NeMo-Guardrails#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/NeMo-Guardrails#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/NeMo-Guardrails#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/NeMo-Guardrails#troubleshooting)

# Installation
Further installation instructions can be found on the [NeMo Guardrails repository](https://github.com/NVIDIA/NeMo-Guardrails)

## Installing NeMo Guardrails on Docker Linux Image

### Requirements
* Python 3.8, 3.9, 3.10 or 3.11 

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

### Run the NeMo Guardrails installer
* Run the installer
     * `-q` reduces output during installation
     * `-U` upgrades package to latest version 
```
RUN pip install -qU nemoguardrails
```
![image](https://github.com/user-attachments/assets/20901798-975a-457f-a4fe-35233c4a007c)
# Configuration

# Implementation

# Usage

# Troubleshooting