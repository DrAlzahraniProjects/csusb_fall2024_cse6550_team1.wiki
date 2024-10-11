# Contents

1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/StreamLit#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/StreamLit#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/StreamLit#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/StreamLit#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki/StreamLit#troubleshooting)

# Installation
## Inside the Dockerfile
To set up Streamlit in a Docker container, create a Dockerfile with these steps:
* Add Python Packages and Requirements

Start by copying the `requirements.txt` file to the container and installing the required Python packages:

```COPY requirements.txt /app/requirements.txt```

`RUN mamba install --yes --file requirements.txt && mamba clean --all -f -y`

* Streamlit Server Setup

Set up environment variables for running the Streamlit server, customizing the URL path and port as needed:
`ENV STREAMLIT_SERVER_BASEURLPATH=/team1`

`ENV STREAMLIT_SERVER_PORT=5001`

* Run Streamlit Application

Define the command to run the Streamlit app on startup:

`ENV PATH=/opt/miniforge/envs/team1_env/bin:$PATH`

`ENTRYPOINT ["python"]`

`CMD ["app.py"]`




# Configuration

# Implementation

# Usage

# Troubleshooting