# Contents

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mamba#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mamba#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mamba#implmentation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mamba#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mamba#troubleshooting)

# Installation

## Installing Mamba on Docker

### Download Mamba from conda-forge repository

```
RUN wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-$(uname)-$(uname -m).sh" -O mambaforge.sh
```

### Run Mamba installer

```
RUN bash mambaforge.sh -b -p /opt/mambaforge
```

### Remove Mamba installer file

```
RUN rm mambaforge.sh
```

# Configuration

### Add Mamba to system PATH

```
ENV PATH=/opt/mambaforge/bin:$PATH
```

### Create a new environment with Python 3.10

```
RUN mamba create -n team1_env python=3.10 -y
```

### Copy Mamba requirements

```
COPY requirements.txt /app/requirements.txt
```

### Install requirements with Mamba environment

```
RUN mamba install -y --file requirements.txt
```

### Activate Mamba environment

```
SHELL ["mamba", "run", "-n", "team1_env", "/bin/bash", "-c"]
```

### Clean Mamba environment

```
RUN mamba clean --all -f -y
```

### Add Mamba environment to system PATH

```
ENV PATH=/opt/mambaforge/envs/team1_env/bin:$PATH
```

# Implementation

# Usage

# Troubleshooting