# Contents

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mamba#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mamba#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mamba#implmentation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mamba#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mamba#troubleshooting)

# Installation

Further installation instructions can be found on the [miniforge repository](https://github.com/conda-forge/miniforge)

## Installing Mamba on Docker Linux Image

### Download Mamba from conda-forge repository
* Downloads the latest mambaforge installation from [miniforge repository](https://github.com/conda-forge/miniforge)
* Saves the file as `mambaforge.sh`
```
RUN wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-$(uname)-$(uname -m).sh" -O mambaforge.sh
```

### Run Mamba installer
* Runs the installer
    * `-b` batch installation mode (no user input needed)
    * `-p /opt/mambaforge` specifies installation directory
```
RUN bash mambaforge.sh -b -p /opt/mambaforge
```

### Remove Mamba installer file
* Removes installation file
    * No longer needed as Mamba is installed
```
RUN rm mambaforge.sh
```

# Configuration

### Add Mamba to system PATH
* Adds Mamba base environment to PATH
    * Useful if running commands from base environment
```
ENV PATH=/opt/mambaforge/bin:$PATH
```

### Create a new environment with Python 3.10
* Creates a new environment
    * `-n team1_env` defines environment name as `team1_env`
    * `python=3.10` specifies Python version to install
    * `-y` automatically sets confirmation to yes (no user input needed)
```
RUN mamba create -n team1_env python=3.10 -y
```

### Copy Mamba requirements
* Copies the `requirements.txt` file to Docker image
    * `requirements.txt` should contain packages to install
```
COPY requirements.txt /app/requirements.txt
```

### Install requirements with Mamba environment
* Installs all requirements from `requirements.txt`
    * `-y` automatically sets confirmation to yes (no user input needed)
    * `--file requirements.txt` specifies the file that requirements are stored in
```
RUN mamba install -y --file requirements.txt
```

### Activate Mamba environment
* Sets Docker RUN command to use specified Mamba environment
```
SHELL ["mamba", "run", "-n", "team1_env", "/bin/bash", "-c"]
```

### Clean Mamba environment
* Cleans unused and cached packages from Mamba environment
    * `--all` remove index cache, lock files, unused cache packages, tarballs, and logfiles
    * `-f` remove all writable package caches
    * `-y` automatically sets confirmation to yes (no user input needed)
```
RUN mamba clean --all -f -y
```

### Add Mamba environment to system PATH
* Adds Mamba base environment to PATH
    * Useful when running commands for a specific environment
```
ENV PATH=/opt/mambaforge/envs/team1_env/bin:$PATH
```

# Implementation

# Usage

# Troubleshooting