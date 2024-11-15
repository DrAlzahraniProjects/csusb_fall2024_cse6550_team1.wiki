# Contents

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mamba#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mamba#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mamba#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mamba#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/Mamba#troubleshooting)

# Installation

Further installation instructions can be found on the [miniforge repository](https://github.com/conda-forge/miniforge)

## Installing Mamba on Docker Linux Image

### Download Mamba from conda-forge repository
* Downloads the latest mambaforge installation from [miniforge repository](https://github.com/conda-forge/miniforge)
* Saves the file as `mambaforge.sh`
    * `-q` turns off wget output
    * `-O mambaforge.sh` specifies saved file name (doesn't effect which file is downloaded)
```
RUN wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-$(uname)-$(uname -m).sh" -O mambaforge.sh
```
* _Your output should be blank like the screenshot below:_

![image](https://github.com/user-attachments/assets/0162a87f-30fd-47f0-9ceb-5f4a6a782fb6)


### Run Mamba installer
* Runs the installer
    * `-b` batch installation mode (no user input needed)
    * `-p /opt/mambaforge` specifies installation directory
```
RUN bash mambaforge.sh -b -p /opt/mambaforge
```
* _Your output should look similar to this:_

![image](https://github.com/user-attachments/assets/4baa74cf-8653-496d-b6c0-b6bc75627481)


### Remove Mamba installer file
* Removes installation file
    * No longer needed as Mamba is installed
```
RUN rm mambaforge.sh
```
* _Your output should be blank like the screenshot below:_

![image](https://github.com/user-attachments/assets/24db1942-9827-4a3a-959c-b162232b75ef)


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
* _Your output should look similar to this:_

![image](https://github.com/user-attachments/assets/005102a4-c9c5-4181-b747-f3ba3cfbff1f)


### Copy Mamba requirements
* Copies the `requirements.txt` file to Docker image
    * `requirements.txt` should contain packages to install
```
COPY requirements.txt /app/requirements.txt
```
* _Your output will look like this:_

![image](https://github.com/user-attachments/assets/b80a70ff-fc5d-430e-8a2f-c635a0965b4d)


### Install requirements with Mamba environment
* Installs all requirements from `requirements.txt`
    * `-y` automatically sets confirmation to yes (no user input needed)
    * `--file requirements.txt` specifies the file that requirements are stored in
```
RUN mamba install -y --file requirements.txt
```
* _Your output should look similar to this:_

![image](https://github.com/user-attachments/assets/af918a14-ac10-434c-b967-5facb8ad2b52)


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
* _Your output should look similar to this:_

![image](https://github.com/user-attachments/assets/a36a432e-ea9d-4883-802d-eda29ac77f8e)


### Add Mamba environment to system PATH
* Adds Mamba base environment to PATH
    * Useful when running commands for a specific environment
```
ENV PATH=/opt/mambaforge/envs/team1_env/bin:$PATH
```

# Implementation

## Mamba implementation on a Docker Linux image
```
RUN arch=$(uname -m) && \
	if [ "${arch}" = "x86_64" ]; then \
		wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-x86_64.sh" -O mambaforge.sh; \
	elif [ "${arch}" = "aarch64" ]; then \
		wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-aarch64.sh" -O mambaforge.sh; \
	else \
		echo "Unsupported architecture: ${arch}"; \
		exit 1; \
	fi && \
	bash mambaforge.sh -b -p /opt/mambaforge && \
	rm mambaforge.sh

ENV PATH=/opt/mambaforge/bin:$PATH

RUN mamba create -n team1_env python=3.10 -y

SHELL ["mamba", "run", "-n", "team1_env", "/bin/bash", "-c"]

COPY requirements.txt /app/requirements.txt

RUN mamba install --yes --file requirements.txt && mamba clean --all -f -y

ENV PATH=/opt/mambaforge/envs/team1_env/bin:$PATH
```
```
RUN arch=$(uname -m) && \
	if [ "${arch}" = "x86_64" ]; then \
		wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-x86_64.sh" -O mambaforge.sh; \
	elif [ "${arch}" = "aarch64" ]; then \
		wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-aarch64.sh" -O mambaforge.sh; \
	else \
		echo "Unsupported architecture: ${arch}"; \
		exit 1; \
	fi && \
	bash mambaforge.sh -b -p /opt/mambaforge && \
	rm mambaforge.sh
```
* This command will download and run the Mamba installer automatically for both AMD64 and ARM64
```
ENV PATH=/opt/mambaforge/bin:$PATH

RUN mamba create -n team1_env python=3.10 -y
```
* These commands will set the ENV variable and create a new Mamba environment
```
SHELL ["mamba", "run", "-n", "team1_env", "/bin/bash", "-c"]

COPY requirements.txt /app/requirements.txt

RUN mamba install --yes --file requirements.txt && mamba clean --all -f -y
```
* These command will enable the new Mamba environment and install the requirements from `requirements.txt`
```
ENV PATH=/opt/mambaforge/envs/team1_env/bin:$PATH
```
* This command will activate the newly created environment from Mamba

* _The application successfully build if your output looks like:_

![image](https://github.com/user-attachments/assets/f7ae3946-6ef0-4698-aa17-5a258f49115b)


# Usage

## Usage of Mamba inside Dockerfile
* `ENTRYPOINT ["python"]` defines entry point as Python
    * Python version used is taken from Mamba environment in PATH
* `CMD ["app.py"]` specifies which python file to execute
    * `app.py` contains our NGINX, StreamLit, and Jupyter executes
* Uses Python installed through Mamba to execute the needed script files
```
ENTRYPOINT ["python"]
CMD ["app.py"]
```

# Troubleshooting
### Mamba download failed
1. Check your Docker image for operating system specifications
    * Miniforge3 only supports
        * Linux running AMD64, ARM64 and POWER8/9
        * OSX running x86_64, ARM64 (Apple Silicon)
        * Windows running x86_64
2. Ensure Docker has internet connection
3. Ensure commands are typed correctly
4. Manually modify the installation command to specify hardware
    * If you are running Linux x86_64 (AMD64) change installation to
        * ``` RUN wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-x86_64.sh" -O mambaforge.sh ```

### Mamba setup failed
1. Ensure that Mamba is being installed to the `base` environment
    * Do not install any other other packages on `base`
2. Ensure the Mamba download file to ensure it matches the system architecture
    * Miniforge3 only supports
        * Linux running AMD64, ARM64 and POWER8/9
        * OSX running x86_64, ARM64 (Apple Silicon)
        * Windows running x86_64

If these do not work, check the official Mamba troubleshooting available [here](https://mamba.readthedocs.io/en/latest/user_guide/troubleshooting.html)